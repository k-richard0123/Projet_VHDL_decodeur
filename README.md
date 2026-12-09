# Projet Décodeur VHDL : SSTV → image VGA

Décodeur **SSTV** (Slow Scan TeleVision) sur FPGA : la carte **Nexys A7 / Nexys 4** écoute un son avec son micro intégré, reconnaît une image codée en SSTV (modes **Robot 8** et **Robot 36**) et l'affiche sur un écran VGA, en niveaux de gris ou en couleur.

Le son peut être envoyé à vitesse normale ou **accéléré ×2, ×4 ou ×8**, ce qui divise d'autant le temps d'attente (Robot 36 : 36 s → 18 s → 9 s → 4,5 s). Le ×8 est expérimental (voir §3).

Le dossier `html/` contient un **émetteur** : une page web (et un programme C) qui transforme n'importe quelle image en son SSTV, à jouer devant la carte.

```
 image.png ──► [ sstv_station.html ] ──► son (haut-parleur)  ))))  micro de la carte ──► [ FPGA ] ──► écran VGA
```

---

## Sommaire

1. [Principe du SSTV](#1-principe-du-sstv)
2. [Architecture du décodeur](#2-architecture-du-décodeur)
3. [Les vitesses ×2, ×4 et ×8](#3-les-vitesses-2-4-et-8)
4. [Compiler et programmer la carte (Vivado)](#4-compiler-et-programmer-la-carte-vivado)
5. [Utiliser la carte : boutons, switchs, LEDs](#5-utiliser-la-carte--boutons-switchs-leds)
6. [Générer le son d'une image : la page HTML](#6-générer-le-son-dune-image--la-page-html)
7. [Variante en ligne de commande (programme C)](#7-variante-en-ligne-de-commande-programme-c)
8. [Simulation](#8-simulation)
9. [Organisation des fichiers](#9-organisation-des-fichiers)

---

## 1. Principe du SSTV

Le SSTV transmet une image **ligne par ligne** sous forme d'un son dont la **fréquence** code la luminosité du pixel en cours (modulation de fréquence). Il n'y a qu'une fréquence à la fois : décoder revient à **mesurer la fréquence instantanée** et à savoir **à quel moment** de la ligne on se trouve.

| Fréquence | Période | Signification |
|---|---|---|
| 1200 Hz | 833 µs | **Synchro** (début de ligne) |
| 1500 Hz | 667 µs | Noir (0) |
| 1900 Hz | 526 µs | Gris moyen (128), aussi utilisé pour l'en-tête |
| 2300 Hz | 435 µs | Blanc (255) |
| 1100 / 1300 Hz | 909 / 769 µs | Bits « 1 » / « 0 » du code VIS |

La loi est **linéaire en fréquence** : `gris = 255 × (f − 1500) / 800`.

### En-tête d'une image

Avant la première ligne, l'émetteur envoie un en-tête de calibration :
1900 Hz (300 ms) → 1200 Hz (10 ms) → 1900 Hz (300 ms) → **code VIS** (bit de start à 1200 Hz, 8 bits à 1100/1300 Hz de 30 ms chacun, bit de stop). Le code VIS donne le numéro du mode (Robot 8 = 2, Robot 36 = 8).

### Les deux modes décodés

**Robot 8 (noir et blanc)** : image 160 × 120, environ 8 s

```
| synchro 1200 Hz 10 ms | luminance : 160 pixels × 350 µs = 56 ms |
```

**Robot 36 (couleur)** : image 320 × 240, environ 36 s, ligne de 150 ms

```
| synchro 9 ms | palier 1500 Hz 3 ms | Y : 320 px × 275 µs (88 ms) | séparateur 4,5 ms | palier 1,5 ms | chroma : 320 px × 137,5 µs (44 ms) |
```

En Robot 36, chaque ligne transporte la luminance **Y** complète mais **une seule** chrominance :
- séparateur à **1500 Hz** → ligne paire → **R−Y (Cr)** ;
- séparateur à **2300 Hz** → ligne impaire → **B−Y (Cb)**.

La chrominance manquante est reprise de la ligne précédente. La couleur est donc partagée entre deux lignes

---

## 2. Architecture du décodeur

```
 micro PDM ─► PDC_sig16 ─► perio_metre ─► detec_sync ─┬─► luminance ───────────────(gris)──┐
 (1 bit)      (PCM 16 b)    (période T     (synchro    │       │                             ├─► VRAM 320×240 ─► VGA 640×480
                            en µs)          ligne/image)│   chrominance ─► ycbcr_rgb ─(couleur)┘     12 bits
```

Tout le design tourne sur **une seule horloge à 100 MHz**. Les cadences lentes (1 µs, horloge du micro, pixel VGA à 25 MHz) sont des *clock enables* et non des horloges fabriquées en logique. Il y a un seul reset interne, synchronisé.

| Étage | Fichier | Rôle |
|---|---|---|
| 0 | `PDC_sig16.vhd` | Pilote le micro PDM (horloge ≈ 2,38 MHz) et convertit le flux de bits en échantillons PCM signés sur 16 bits : double moyenne glissante sur 64 bits (filtre CIC d'ordre 2), puis suppression de la composante continue (passe-haut ≈ 90 Hz). |
| 1 | `perio_metre.vhd` | Mesure la **période** du son en µs. Il applique un passe-bas (≈ 2,5 kHz), puis détecte les passages par zéro **avec hystérésis** (seuils ±hyst) pour ne pas être trompé par le bruit. T est la somme des deux dernières demi-périodes. |
| 2a | `detec_sync.vhd` | Repère le **1200 Hz** (T entre 750 et 930 µs). Une synchro qui dure ≥ 6 ms produit `sync_val`, qui marque le début de la ligne. Une synchro très longue (≥ 20 ms, c'est-à-dire l'en-tête VIS) produit `sync_image`, qui ramène l'écriture en haut de l'image. Un « trou » de 500 µs est toléré avant de déclarer la fin de la synchro. |
| 2b | `luminance.vhd` + `rom_gris.vhd` | Machine à états calée sur la ligne (ATTENTE → PALIER → SCAN_Y). À la fin de chaque pixel, la ROM convertit T en niveau de gris (0..255). |
| 2c | `chrominance.vhd` | Démarre après la luminance. Il lit le séparateur (vote entre 1500 et 2300 Hz pour décider Cr ou Cb), puis décode les 320 pixels de chroma. Trois buffers de ligne (Y, Cr, Cb) fournissent un pixel complet. |
| 2d | `ycbcr_rgb.vhd` | Conversion YCrCb → RGB en virgule fixe (pipeline sur 2 étages), sortie RGB 4:4:4 sur 12 bits. |
| — | `toplvl.vhd` | Top : choix gris/couleur, compteur de lignes, adresse VRAM = `ligne × 320 + colonne`. En Robot 8, chaque pixel est écrit en **2 × 2** pour remplir l'écran. |
| 3 | `vram.vhd` | RAM double port 320 × 240 × 12 bits (écriture par le décodeur, lecture par le VGA). Écran blanc au démarrage. |
| 4 | `VGAcontroler.vhd`, `VGAdisplay.vhd` | Affichage en 640 × 480 à 60 Hz : chaque pixel de l'image est doublé (×2 en largeur et en hauteur). |
| — | `debug_carte.vhd` | LEDs et afficheur 7 segments d'aide au réglage (voir §5). |

---

## 3. Les vitesses ×2, ×4 et ×8

### Le principe

Pour aller k fois plus vite (k = 2, 4 ou 8), le son est **accéléré** : toutes les durées sont divisées par k et **toutes les fréquences multipliées par k**. C'est exactement le son normal lu en avance rapide.

| Vitesse | Robot 8 | Robot 36 | Synchro | Noir → blanc |
|---|---|---|---|---|
| ×1 | 7,9 s | 36 s | 1200 Hz | 1500 → 2300 Hz |
| ×2 | 4 s | 18 s | 2400 Hz | 3000 → 4600 Hz |
| ×4 | 2 s | 9 s | 4800 Hz | 6000 → 9200 Hz |
| ×8 | 1 s | 4,5 s | 9600 Hz | 12 000 → 18 400 Hz |

*(durées de l'image seule ; le `.wav` contient en plus l'en-tête et 2 × 0,5 s de silence)*

**Pourquoi accélérer tout le son, et pas seulement raccourcir les pixels ?** Le décodeur lit la couleur d'un pixel en mesurant la **période** du son. En Robot 36, un pixel de luminance (275 µs) dure déjà moins qu'une période (526 µs à 1900 Hz). Si on raccourcissait les pixels sans monter les fréquences, chaque mesure couvrirait 4 à 8 pixels et l'image deviendrait floue. En montant les fréquences du même facteur, il y a toujours autant de périodes par pixel qu'en ×1 : la netteté est conservée.

**Pourquoi seulement des puissances de 2 ?** Côté logiciel, 44 100 / 4 = 11 025 Hz et 88 200 / 8 = 11 025 Hz sont des fréquences d'échantillonnage standard. Côté carte, le tick du décodeur vaut 100/k cycles d'horloge : 100, 50, 25 cycles, et 12,5 en ×8. Ce dernier n'étant pas entier, le tick est produit par un **accumulateur de phase** (on ajoute k à chaque cycle, un tick chaque fois qu'on dépasse 100) : en ×8 les ticks sont espacés de 12 et 13 cycles en alternance, soit 12,5 en moyenne, sans dérive. En ×1, ×2 et ×4 cela donne exactement l'ancien diviseur.

### Ce qui change dans le décodeur

L'idée : si le décodeur **compte le temps k fois plus vite**, un son accéléré ×k lui semble identique au son normal. Toutes les constantes (seuils de période, durées, table de gris) restent les mêmes.

- **`toplvl.vhd`** produit un nouveau tick, `tick_t`, toutes les **1/k µs** (100, 50, 25 ou 12,5 cycles en moyenne), à la place de `tick_1us`, pour `perio_metre` et `detec_sync`. Un son à 1900×k Hz donne donc toujours T = 526 « ticks ».
- **`perio_metre.vhd`** et **`detec_sync.vhd`** ne changent pas : ils comptent en ticks. Le passe-bas de `perio_metre`, calculé par tick, voit sa coupure passer automatiquement de 2,5 kHz à 5 kHz (×2), 10 kHz (×4) puis 20 kHz (×8). Sans cela, il écraserait les sons aigus.
- **`luminance.vhd`** et **`chrominance.vhd`** comptent les durées en cycles de 100 MHz. Ils reçoivent une entrée `pas` = k et leur compteur avance de k à chaque cycle au lieu de 1. Quand une durée est atteinte, le dépassement est conservé (`timer <= timer + pas - DUREE`) : aucune dérive, même pour 137,5 µs qui n'est pas un multiple de 4 ou de 8.
- **`debug_carte.vhd`** garde la vraie microseconde (`tick_1us`) pour faire clignoter les LEDs. L'afficheur montre T **en ticks**, donc les repères 833 / 666 / 526 / 434 restent valables à toutes les vitesses.
- **`PDC_sig16.vhd`** : en ×1, ×2 et ×4, l'horloge du micro reste à 2,38 MHz et le filtre laisse passer 9,2 kHz (atténuation d'environ 2 dB). En **×8**, l'entrée `rapide` passe l'horloge du micro à **3,125 MHz** (100 / (2 × 16), dans la plage 1 à 3,3 MHz du micro) : un échantillon dure alors 2,6 ticks au lieu de 3,4, et le filtre (nul à 49 kHz au lieu de 37 kHz) atténue moins les aigus. Le retard du filtre s'applique à la fois à la synchro et aux pixels, donc il se compense. La VRAM et le VGA ne changent pas.
- **Changer de vitesse efface l'écran** et ramène l'écriture en haut, comme BTNC.

### Ce qu'on perd en vitesse

Comme le tick raccourcit avec la vitesse, l'écart noir/blanc vaut toujours 232 ticks : la table de gris garde sa finesse. Ce qui se dégrade, c'est la **précision de chaque mesure**. Le micro fournit un échantillon toutes les 0,42 µs (2,38 MHz), et c'est le pas avec lequel on repère un passage par zéro. Ce pas vaut 0,4 tick en ×1, 0,8 en ×2, 1,7 en ×4, et 2,6 en ×8 (micro à 3,125 MHz).

| | ×1 | ×2 | ×4 | ×8 |
|---|---|---|---|---|
| Incertitude sur un passage par zéro (en ticks) | 0,4 | 0,8 | 1,7 | 2,6 |
| Erreur moyenne en simulation (Robot 8, son faible) | 1 / 256 | 3 / 256 | 5 / 256 | 7 / 256 |

*(`tb_chaine_gris`, GHDL, préambule de 5 ms réelles ; en ×8 avec un micro resté à 2,38 MHz l'erreur montait à 12 / 256)*

Le VGA n'affiche que **16 niveaux** par couleur (4 bits), soit un pas de 16 sur 256 : une erreur de 4 reste presque invisible. La vraie limite est **acoustique** : à 9,2 kHz le son est très aigu, certains haut-parleurs de téléphone faiblissent, et la longueur d'onde (3,7 cm) rend le signal sensible aux réflexions. Il faut coller le haut-parleur au micro et ne plus le bouger. **Le ×8 est expérimental** : le micro de la carte est donné jusqu'à 15 kHz et le ×8 monte jusqu'à 18,4 kHz (blanc). Les blancs arrivent donc plus faibles : mettre l'hystérésis à 64 (SW1-SW0 = 01) si le vu-mètre est bas, utiliser un haut-parleur qui rend bien les aigus (PC plutôt que téléphone), et retomber en ×4 si les zones claires sont bruitées. Beaucoup de personnes entendent mal, ou pas du tout, au-delà de 15 kHz : c'est normal que le son ×8 paraisse « vide » dans les aigus.

---

## 4. Compiler et programmer la carte (Vivado)

1. **Créer un projet** Vivado (*RTL Project*), carte **Nexys A7-100T** (FPGA `xc7a100tcsg324-1`).
2. **Design Sources** : ajouter tous les `.vhd` de `source/` **sauf** `tb.vhd` et `tb_chaine_gris.vhd`.
3. **Simulation Sources** : ajouter `tb.vhd` et `tb_chaine_gris.vhd` (bancs de test).
4. **Constraints** : ajouter **uniquement `nexys4.xdc`**. Le fichier `Nexys-A7-100T-Master.xdc` est le fichier de référence de Digilent : s'il est actif en même temps, les broches seront en double.
5. Vérifier que le top est bien **`top_sstv`** (clic droit sur le fichier → *Set as Top*).
6. *Run Synthesis* → *Run Implementation* → *Generate Bitstream*.
7. *Open Hardware Manager* → *Open Target* → *Auto Connect* → *Program Device*.

Branchements : câble USB (alimentation et programmation) et écran sur le port **VGA**. Le micro est **déjà intégré** à la carte, rien à brancher.

---

## 5. Utiliser la carte : boutons, switchs, LEDs

### Boutons

| Bouton | Effet |
|---|---|
| **CPU_RESET** (rouge) | Remet tout le décodeur à zéro. |
| **BTNC** (bouton central) | Efface l'écran en **blanc** et ramène l'écriture en haut de l'image. |

### Interrupteurs

| Switch | Bas (0) | Haut (1) |
|---|---|---|
| **SW14** : mode | **Robot 8** (160 × 120, affiché en 2 × 2, toujours N&B) | **Robot 36** (320 × 240) |
| **SW12** : vitesse ×4 | — | Son accéléré **×4** (**×8** avec SW11 en haut) |
| **SW11** : vitesse ×2 | — | Son accéléré **×2** (**×8** avec SW12 en haut) |
| **SW13** : couleur | Niveaux de gris | **Couleur** (en Robot 36 seulement) |
| **SW15** : mode libre | Normal : chaque ligne démarre sur une synchro détectée | Ignore la synchro et lance une ligne toutes les 66,7 ms (R8) ou 150 ms (R36), divisées par la vitesse. Sert à vérifier que le son est bien converti en gris même si la synchro n'est pas détectée. |
| **SW1-SW0** : hystérésis | voir ci-dessous | |
| **SW2** : front micro | Normal (lecture sur front montant) | Lecture sur front descendant (débogage du micro) |

**Vitesse (SW12, SW11)** : elle doit correspondre à celle du son émis.

| SW12 | SW11 | Vitesse | LED7 | LED6 | LED5 |
|---|---|---|---|---|---|
| bas | bas | ×1 (SSTV standard) | éteinte | éteinte | éteinte |
| bas | haut | ×2 | éteinte | éteinte | allumée |
| haut | bas | ×4 | éteinte | allumée | éteinte |
| haut | haut | ×8 | allumée | éteinte | éteinte |

⚠️ Avant, SW12 + SW11 en haut donnait ×4 : c'est maintenant ×8.

Changer la vitesse efface l'écran.

**Seuil d'hystérésis (SW1, SW0)** :

| SW1 SW0 | Seuil | Quand l'utiliser |
|---|---|---|
| 0 0 | 128 | Par défaut |
| 0 1 | 64 | Son très faible |
| 1 0 | 256 | Son fort |
| 1 1 | 512 | Son fort **et** bruité |

### LEDs

| LED | Signification |
|---|---|
| LED0 | Clignote à 1 Hz : le FPGA tourne. |
| LED1 | La fréquence mesurée est dans la bande SSTV (1100 à 2400 Hz). |
| LED2 | Du **1200 Hz** est entendu. |
| LED3 | Synchro **validée** (reste allumée 1 s). |
| LED4 | Des pixels sont écrits dans la VRAM. |
| LED5 / LED6 / LED7 | Vitesse ×2 / ×4 / ×8 sélectionnée. |
| LED8 à LED15 | **Vu-mètre** du micro (LED8 ≥ 128 … LED15 ≥ 16384). Il faut **au moins LED9-LED10 allumées** pour un décodage fiable. |

### Afficheur 7 segments

- **4 chiffres de droite** : période mesurée **T en ticks** (1 tick = 1 µs en ×1, 0,5 µs en ×2, 0,25 µs en ×4, 0,125 µs en ×8). Les repères sont les mêmes à toutes les vitesses : 833 = synchro, 666 = noir, 526 = gris moyen, 434 = blanc.
- **3 chiffres de gauche** : numéro de la **ligne** en cours d'écriture (0 à 239).

### Procédure type

1. Programmer la carte : l'écran devient blanc.
2. Choisir le mode avec **SW14** (et **SW13** pour la couleur), puis la vitesse avec **SW12 / SW11**, en accord avec le son émis.
3. Laisser SW15 en bas, et SW1, SW0, SW2 en bas.
4. Appuyer sur **BTNC** pour repartir d'un écran propre.
5. Lancer le son SSTV (§6) sur un téléphone ou un PC, haut-parleur **à quelques centimètres du micro** de la carte, dans une pièce calme.
6. Pendant l'en-tête (1900 Hz), l'afficheur doit indiquer ≈ 526. Ensuite LED2 et LED3 clignotent à chaque ligne, le compteur de lignes défile, et l'image se dessine.

### Dépannage

| Symptôme | Piste |
|---|---|
| Vu-mètre éteint ou seulement LED8 | Son trop faible ou trop loin : monter le volume, approcher le haut-parleur, ou passer SW1-SW0 à `01`. |
| T affiché instable, image très bruitée | Bruit ambiant ou volume saturé : réduire le volume, essayer un seuil plus grand (`10` ou `11`). |
| LED2 jamais allumée | Le 1200 Hz n'est pas vu : vérifier le vu-mètre, puis tester avec **SW15 en haut** pour voir si les niveaux de gris arrivent quand même. |
| Image en biais ou décalée | Synchro manquée sur certaines lignes : améliorer le signal (volume, distance), vérifier que le **mode du son** correspond à **SW14**. |
| Rien ne se passe, T affiché très petit ou très grand | La **vitesse** du son ne correspond pas à SW12 / SW11 : un son ×4 lu en ×1 affiche T ≈ 130 à 210 ; un son ×1 lu en ×4 affiche T ≈ 1700 à 3300. |
| Ça marche en ×1 mais pas en ×4 | Problème acoustique : coller le haut-parleur au micro, baisser un peu le volume, essayer un autre haut-parleur (PC plutôt que téléphone), ou passer en ×2. |
| L'image ne commence pas en haut | L'en-tête VIS n'a pas été entendu (son lancé en cours de route) : appuyer sur **BTNC** et relancer le son depuis le début. |
| Couleurs fausses | Vérifier SW14 en haut et SW13 en haut, et que le son est bien en **Robot 36 couleur**. Les deux premières lignes peuvent être fausses (Cr ou Cb pas encore reçu). |

---

## 6. Générer le son d'une image : la page HTML

`html/sstv_station.html` est une page autonome : **tout se calcule dans le navigateur**, sans installation ni serveur. Elle sert à la fois d'**émetteur** (image → son) et de **récepteur** logiciel (son → image), ce qui permet de vérifier un son avant de l'envoyer à la carte.

### Ouvrir la page

1. Dans l'explorateur de fichiers, ouvrir le dossier `html/`.
2. Double-cliquer sur `sstv_station.html`, ou faire un clic droit → *Ouvrir avec* → Chrome, Edge ou Firefox.

La page fonctionne hors ligne. Seule la police d'affichage vient d'Internet : sans connexion, la page reste utilisable avec une police par défaut.

### Émettre (image → son)

1. **Mode** : choisir le mode correspondant aux switchs de la carte.
   - **Robot 8 N&B** ↔ SW14 **en bas**
   - **Robot 36 couleur** ↔ SW14 **en haut** (SW13 en haut pour la couleur, en bas pour n'afficher que le gris)
2. **Cadrage** :
   - *Image entière* : toute l'image, bandes noires si le format ne correspond pas ;
   - *Remplir (rogner)* : remplit le cadre et coupe ce qui dépasse ;
   - *Étirer* : déforme l'image pour remplir le cadre.
3. **Vitesse** : ×1, ×2, ×4 ou ×8, la même que sur la carte (SW12 / SW11). Le fichier s'appelle alors par exemple `photo_r36_x4.wav`, et la page affiche la durée et la plage de fréquences.
4. **Échantillonnage** : laisser **44100 Hz**. En ×2, il faut au moins 22 050 Hz, en ×4 au moins 44 100 Hz et en ×8 au moins 88 200 Hz : la page relève le réglage automatiquement si besoin.
5. **Choisir une image…**, ou glisser-déposer une image sur la page, ou cliquer sur **Mire d'exemple** pour un premier test.
6. Le son est généré. Deux possibilités :
   - **Enregistrer le .wav** et le lire sur un téléphone ou un PC posé devant la carte ;
   - ou lire directement le son depuis la page, avec les haut-parleurs du PC.

> ⚠️ **Robot 36 N&B vs Robot 36 couleur.** Le décodeur FPGA attend la structure de ligne du **Robot 36 couleur** (Y sur 88 ms). Le mode « Robot 36 N&B » de la page utilise une autre structure de ligne (synchro 12 ms, luminance 138 ms) et **ne sera pas décodé correctement** par la carte. Pour une image en gris sur la carte, émettre en **Robot 36 couleur** et mettre **SW13 en bas**.

### Recevoir (son → image) pour vérifier

- **Décoder ce signal →** : envoie directement le son généré au récepteur de la page.
- **Ouvrir un audio…** : décode un fichier `.wav`, `.mp3`, `.ogg`, etc.
- **Détection du mode** : *Automatique (code VIS)* lit le mode dans l'en-tête ; on peut aussi forcer un mode.
- **Vitesse** : *Automatique* essaie ×1, ×2, ×4 et ×8 en parallèle et garde celle dont l'en-tête est valide (indiquée dans le journal, par exemple « VIS 2, vitesse ×4 »). On peut aussi imposer une vitesse.
- **Décoder** (rapide) ou **Lire et décoder** (en temps réel, avec le son).
- **Micro** : décode ce qu'entend le micro du PC (le navigateur demande l'autorisation). C'est pratique pour tester un son joué par un téléphone.
- **Enregistrer l'image** : exporte le résultat en PNG.

Si le récepteur de la page décode bien le `.wav`, mais pas la carte, le problème vient de la partie acoustique ou FPGA et non du son.

**Comment la page gère la vitesse.** Un son accéléré ×k échantillonné à 44 100 Hz contient exactement les mêmes échantillons que le son normal échantillonné à 44 100 / k Hz. La page encode donc le son normal à 11 025 Hz (pour ×4) et écrit 44 100 Hz dans l'en-tête du `.wav`. À la réception, elle décode à 44 100 / k Hz. Le cœur de l'encodeur et du décodeur n'a pas changé. Les spectrogrammes sont tracés à l'échelle « normale », et leurs étiquettes affichent les fréquences réelles.

---

## 7. Variante en ligne de commande (programme C)

`html/sstv_robot_1.c` fait la même chose que l'émetteur de la page, mais en ligne de commande. Il produit un `.wav` à partir d'une image (JPG, PNG, BMP…).

**Compilation** (sous Linux, ou sous Windows avec MinGW ou WSL) : le programme inclut `stb_image.h`, il faut donc d'abord renommer `stb_image_1.h` en `stb_image.h` dans le même dossier.

```bash
cd html
cp stb_image_1.h stb_image.h
gcc -O2 -Wall -o sstv_robot sstv_robot_1.c -lm
```

**Utilisation** :

```bash
./sstv_robot -m r36 photo.jpg photo_r36.wav     # Robot 36 couleur (défaut)
./sstv_robot -m r8bw photo.jpg photo_r8.wav     # Robot 8 N&B
./sstv_robot -m r36 -f crop -p apercu.ppm photo.jpg sortie.wav
./sstv_robot -m r36 -k 4 photo.jpg photo_r36_x4.wav   # Robot 36 couleur, 4x plus rapide
./sstv_robot -m r36 -k 8 -r 88200 photo.jpg photo_r36_x8.wav   # 8x plus rapide (88,2 kHz conseillé)
```

| Option | Valeurs |
|---|---|
| `-m` | `r8bw`, `r36bw`, `r36` (défaut). Comme pour la page HTML, utiliser `r8bw` ou `r36` avec la carte. |
| `-f` | `fit` (défaut), `crop`, `stretch` |
| `-r` | fréquence d'échantillonnage (défaut 44100) |
| `-v` | volume 0.0 à 1.0 (défaut 0.8) |
| `-p` | enregistre aussi l'image redimensionnée en `.ppm` |
| `-k` | vitesse `1` (défaut), `2`, `4` ou `8`. Il faut `-r` ≥ 22050 en ×2, ≥ 44100 en ×4 et ≥ 44100 en ×8 (88200 conseillé). |
| `-h` | aide |

---

## 8. Simulation

`tb_chaine_gris.vhd` simule toute la chaîne (faux micro PDM → `PDC_sig16` → `perio_metre` → `detec_sync` → `luminance`) sur une ligne Robot 8 en dégradé, et vérifie le gris de chaque pixel. Le générique **`VITESSE`** (1, 2 ou 4) accélère le son et règle le décodeur comme dans `toplvl`.

- **Vivado** : *Simulation Settings* → *Generics/Parameters* → `VITESSE=4`, puis *Run Simulation* et `run 100 ms`.
- **GHDL** (dans `source/`) :

```bash
ghdl -a --std=08 rom_gris.vhd PDC_sig16.vhd perio_metre.vhd detec_sync.vhd luminance.vhd tb_chaine_gris.vhd
ghdl -e --std=08 tb_chaine_gris
ghdl -r --std=08 tb_chaine_gris -gVITESSE=4
```

La simulation s'arrête d'elle-même sur « Simulation terminee » (signalé comme un *failure* : c'est normal). Résultats obtenus : erreur moyenne de 1, 2 et 4 niveaux de gris sur 256 pour ×1, ×2 et ×4.

---

## 9. Organisation des fichiers

```
Decodeur_VHDL/
├── README.md
├── source/                      ← design VHDL
│   ├── toplvl.vhd               top (entité top_sstv)
│   ├── PDC_sig16.vhd            micro PDM → PCM 16 bits
│   ├── perio_metre.vhd          mesure de période (hystérésis)
│   ├── detec_sync.vhd           détection synchro ligne / en-tête VIS
│   ├── luminance.vhd            décodage Y
│   ├── rom_gris.vhd             ROM période → niveau de gris
│   ├── chrominance.vhd          décodage Cr / Cb (Robot 36)
│   ├── ycbcr_rgb.vhd            conversion YCrCb → RGB
│   ├── multiplex_gris_couleur.vhd ancien aiguillage (non utilisé : fait dans toplvl)
│   ├── vram.vhd                 mémoire image 320×240×12 bits
│   ├── VGAcontroler.vhd         balayage VGA 640×480 @ 60 Hz
│   ├── VGAdisplay.vhd           VRAM + contrôleur VGA
│   ├── debug_carte.vhd          LEDs + 7 segments
│   ├── tb_chaine_gris.vhd       banc de test de la chaîne (générique VITESSE)
│   ├── tb.vhd                   banc de test de multiplex_gris_couleur
│   ├── nexys4.xdc               contraintes utilisées
│   └── Nexys-A7-100T-Master.xdc référence Digilent (non utilisée)
└── html/                        ← émetteur / récepteur SSTV
    ├── sstv_station.html        page web autonome
    ├── sstv_robot_1.c           encodeur en ligne de commande (option -k)
    └── stb_image_1.h            bibliothèque de lecture d'images
```
