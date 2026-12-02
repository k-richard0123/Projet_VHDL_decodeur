# Projet Décodeur VHDL : SSTV → image VGA

Décodeur **SSTV** (Slow Scan TeleVision) sur FPGA : la carte **Nexys A7 / Nexys 4** écoute un son avec son micro intégré, reconnaît une image codée en SSTV (modes **Robot 8** et **Robot 36**) et l'affiche sur un écran VGA, en niveaux de gris ou en couleur.

Le dossier `html/` contient un **émetteur** : une page web (et un programme C) qui transforme n'importe quelle image en son SSTV, à jouer devant la carte.

```
 image.png ──► [ sstv_station.html ] ──► son (haut-parleur)  ))))  micro de la carte ──► [ FPGA ] ──► écran VGA
```

---

## Sommaire

1. [Principe du SSTV](#1-principe-du-sstv)
2. [Architecture du décodeur](#2-architecture-du-décodeur)
3. [Compiler et programmer la carte (Vivado)](#3-compiler-et-programmer-la-carte-vivado)
4. [Utiliser la carte : boutons, switchs, LEDs](#4-utiliser-la-carte--boutons-switchs-leds)
5. [Générer le son d'une image : la page HTML](#5-générer-le-son-dune-image--la-page-html)
6. [Variante en ligne de commande (programme C)](#6-variante-en-ligne-de-commande-programme-c)
7. [Organisation des fichiers](#7-organisation-des-fichiers)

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

La chrominance manquante est reprise de la ligne précédente. La couleur est donc partagée entre deux lignes.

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
| — | `debug_carte.vhd` | LEDs et afficheur 7 segments d'aide au réglage (voir §4). |

---

## 3. Compiler et programmer la carte (Vivado)

1. **Créer un projet** Vivado (*RTL Project*), carte **Nexys A7-100T** (FPGA `xc7a100tcsg324-1`).
2. **Design Sources** : ajouter tous les `.vhd` de `source/` **sauf** `tb.vhd` et `tb_chaine_gris.vhd`.
3. **Simulation Sources** : ajouter `tb.vhd` et `tb_chaine_gris.vhd` (bancs de test).
4. **Constraints** : ajouter **uniquement `nexys4.xdc`**. Le fichier `Nexys-A7-100T-Master.xdc` est le fichier de référence de Digilent : s'il est actif en même temps, les broches seront en double.
5. Vérifier que le top est bien **`top_sstv`** (clic droit sur le fichier → *Set as Top*).
6. *Run Synthesis* → *Run Implementation* → *Generate Bitstream*.
7. *Open Hardware Manager* → *Open Target* → *Auto Connect* → *Program Device*.

Branchements : câble USB (alimentation et programmation) et écran sur le port **VGA**. Le micro est **déjà intégré** à la carte, rien à brancher.

---

## 4. Utiliser la carte : boutons, switchs, LEDs

### Boutons

| Bouton | Effet |
|---|---|
| **CPU_RESET** (rouge) | Remet tout le décodeur à zéro. |
| **BTNC** (bouton central) | Efface l'écran en **blanc** et ramène l'écriture en haut de l'image. |

### Interrupteurs

| Switch | Bas (0) | Haut (1) |
|---|---|---|
| **SW14** : mode | **Robot 8** (160 × 120, affiché en 2 × 2, toujours N&B) | **Robot 36** (320 × 240) |
| **SW13** : couleur | Niveaux de gris | **Couleur** (en Robot 36 seulement) |
| **SW15** : mode libre | Normal : chaque ligne démarre sur une synchro détectée | Ignore la synchro et lance une ligne toutes les 66,7 ms (R8) ou 150 ms (R36). Sert à vérifier que le son est bien converti en gris même si la synchro n'est pas détectée. |
| **SW1-SW0** : hystérésis | voir ci-dessous | |
| **SW2** : front micro | Normal (lecture sur front montant) | Lecture sur front descendant (débogage du micro) |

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
| LED8 à LED15 | **Vu-mètre** du micro (LED8 ≥ 128 … LED15 ≥ 16384). Il faut **au moins LED9-LED10 allumées** pour un décodage fiable. |

### Afficheur 7 segments

- **4 chiffres de droite** : période mesurée **T en µs**. Repères : 833 = 1200 Hz (synchro), 666 = 1500 Hz (noir), 526 = 1900 Hz, 434 = 2300 Hz (blanc).
- **3 chiffres de gauche** : numéro de la **ligne** en cours d'écriture (0 à 239).

### Procédure type

1. Programmer la carte : l'écran devient blanc.
2. Choisir le mode avec **SW14** (et **SW13** pour la couleur), en accord avec le mode du son émis.
3. Laisser SW15 en bas, et SW1, SW0, SW2 en bas.
4. Appuyer sur **BTNC** pour repartir d'un écran propre.
5. Lancer le son SSTV (§5) sur un téléphone ou un PC, haut-parleur **à quelques centimètres du micro** de la carte, dans une pièce calme.
6. Pendant l'en-tête (1900 Hz), l'afficheur doit indiquer ≈ 526. Ensuite LED2 et LED3 clignotent à chaque ligne, le compteur de lignes défile, et l'image se dessine.

### Dépannage

| Symptôme | Piste |
|---|---|
| Vu-mètre éteint ou seulement LED8 | Son trop faible ou trop loin : monter le volume, approcher le haut-parleur, ou passer SW1-SW0 à `01`. |
| T affiché instable, image très bruitée | Bruit ambiant ou volume saturé : réduire le volume, essayer un seuil plus grand (`10` ou `11`). |
| LED2 jamais allumée | Le 1200 Hz n'est pas vu : vérifier le vu-mètre, puis tester avec **SW15 en haut** pour voir si les niveaux de gris arrivent quand même. |
| Image en biais ou décalée | Synchro manquée sur certaines lignes : améliorer le signal (volume, distance), vérifier que le **mode du son** correspond à **SW14**. |
| L'image ne commence pas en haut | L'en-tête VIS n'a pas été entendu (son lancé en cours de route) : appuyer sur **BTNC** et relancer le son depuis le début. |
| Couleurs fausses | Vérifier SW14 en haut et SW13 en haut, et que le son est bien en **Robot 36 couleur**. Les deux premières lignes peuvent être fausses (Cr ou Cb pas encore reçu). |

---

## 5. Générer le son d'une image : la page HTML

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
3. **Échantillonnage** : laisser **44100 Hz**.
4. **Choisir une image…**, ou glisser-déposer une image sur la page, ou cliquer sur **Mire d'exemple** pour un premier test.
5. Le son est généré. Deux possibilités :
   - **Enregistrer le .wav** et le lire sur un téléphone ou un PC posé devant la carte ;
   - ou lire directement le son depuis la page, avec les haut-parleurs du PC.

> ⚠️ **Robot 36 N&B vs Robot 36 couleur.** Le décodeur FPGA attend la structure de ligne du **Robot 36 couleur** (Y sur 88 ms). Le mode « Robot 36 N&B » de la page utilise une autre structure de ligne (synchro 12 ms, luminance 138 ms) et **ne sera pas décodé correctement** par la carte. Pour une image en gris sur la carte, émettre en **Robot 36 couleur** et mettre **SW13 en bas**.

### Recevoir (son → image) pour vérifier

- **Décoder ce signal →** : envoie directement le son généré au récepteur de la page.
- **Ouvrir un audio…** : décode un fichier `.wav`, `.mp3`, `.ogg`, etc.
- **Détection du mode** : *Automatique (code VIS)* lit le mode dans l'en-tête ; on peut aussi forcer un mode.
- **Décoder** (rapide) ou **Lire et décoder** (en temps réel, avec le son).
- **Micro** : décode ce qu'entend le micro du PC (le navigateur demande l'autorisation). C'est pratique pour tester un son joué par un téléphone.
- **Enregistrer l'image** : exporte le résultat en PNG.

Si le récepteur de la page décode bien le `.wav`, mais pas la carte, le problème vient de la partie acoustique ou FPGA et non du son.

---

## 6. Variante en ligne de commande (programme C)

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
```

| Option | Valeurs |
|---|---|
| `-m` | `r8bw`, `r36bw`, `r36` (défaut). Comme pour la page HTML, utiliser `r8bw` ou `r36` avec la carte. |
| `-f` | `fit` (défaut), `crop`, `stretch` |
| `-r` | fréquence d'échantillonnage (défaut 44100) |
| `-v` | volume 0.0 à 1.0 (défaut 0.8) |
| `-p` | enregistre aussi l'image redimensionnée en `.ppm` |
| `-h` | aide |

---

## 7. Organisation des fichiers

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
│   ├── tb.vhd, tb_chaine_gris.vhd   bancs de test
│   ├── nexys4.xdc               contraintes utilisées
│   └── Nexys-A7-100T-Master.xdc référence Digilent (non utilisée)
└── html/                        ← émetteur / récepteur SSTV
    ├── sstv_station.html        page web autonome
    ├── sstv_robot_1.c           encodeur en ligne de commande
    └── stb_image_1.h            bibliothèque de lecture d'images
```
