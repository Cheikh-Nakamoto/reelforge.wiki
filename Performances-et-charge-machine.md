# Performances et charge machine

Combien de temps, de processeur, de mémoire et de disque prend un montage, étape par étape, **mesuré** sur un
portable modeste le 2026-12-09. Puis ce qui fait chauffer la machine et comment l'alléger.

> **À retenir.** Sur un portable à 4 threads, un court de 30 s demande **environ 35 minutes** de machine, dont
> les trois quarts pour le détourage, la composition et le rendu. La transcription prend 1,5 Go de RAM, le reste
> tient sous 3 Go. Un montage occupe **environ 450 Mo** dans `work/`, et les caches de modèles **environ 4 Go**
> une fois pour toutes. Pendant tout le montage, le processeur reste à 100 °C : prévoir le secteur et une
> surface dure.

## La machine de mesure

| | |
|---|---|
| Processeur | Intel Core i5-7200U, 2 cœurs / 4 threads, 2,5 GHz (3,1 GHz en pointe) |
| Mémoire | 16 Go (15 351 Mio visibles), dont environ 4 à 7 Go libres avec un navigateur et l'éditeur ouverts |
| Carte graphique | Intel HD Graphics 620 intégrée (VAAPI : encodage H.264 matériel), pas de carte dédiée |
| Disque | SSD SATA de 256 Go |
| Système | Ubuntu, Linux 7.0, Node 24.22.1, FFmpeg 8.0.1, HyperFrames 0.8.188 |

C'est une configuration d'entrée de gamme de 2017 : sur une machine récente, les temps baissent beaucoup.

**Au repos** (30 s mesurées avant le montage, avec le bureau, le navigateur et l'éditeur ouverts) : 24 % de CPU
système, 4 055 Mio de RAM disponible au minimum, 60 °C.

## Comment on mesure

Chaque étape est lancée seule, sous `/usr/bin/time -v`, avec un relevé chaque seconde de la RAM de tout l'arbre
de processus (Node, Chrome, ffmpeg, Python), du CPU système (`/proc/stat`), de la RAM disponible (`MemAvailable`),
de la température du processeur et des écritures disque (`/proc/diskstats`) :

```bash
cd ~/reelforge
P=mesure-cli
/usr/bin/time -v node dist/cli.js run rushs/$P.mp4 --style reel-dynamique   # ingest, transcription, plan de coupe
/usr/bin/time -v node dist/cli.js cut $P --apply
/usr/bin/time -v node dist/cli.js step $P matte
/usr/bin/time -v node dist/cli.js step $P beats
/usr/bin/time -v node dist/cli.js step $P compose
/usr/bin/time -v node dist/cli.js step $P audio
/usr/bin/time -v node dist/cli.js step $P render
/usr/bin/time -v node dist/cli.js step $P qa
du -sh work/$P
```

Sur la sortie de `time -v`, on lit `Elapsed (wall clock) time`, `User time`, `System time`,
`Percent of CPU this job got` et `File system outputs`. `Maximum resident set size` ne donne que le plus gros
processus ; la RAM réelle de l'étape (Node, Chrome et ffmpeg ensemble) vient du relevé de l'arbre.

Pour suivre une étape à la main sans script :

```bash
top -b -d 2 -o %CPU | grep -E "node|chrome|ffmpeg|whisper|python" &   # qui travaille
watch -n 2 free -m                                                      # la RAM
watch -n 5 'sensors | grep -i package'                                  # la température (paquet lm-sensors)
```

## Le montage mesuré

`rushs/mesure-cli.mp4` : un rush face caméra de 29,6 s en 1080p, une prise ratée et une reprise annoncée. Style
`reel-dynamique`, deux formats (16:9 et 9:16), qualité `standard`, rendu avec l'encodeur matériel VAAPI détecté
automatiquement. Montage de 17:49 à 18:24, rien d'autre de lourd ne tournait.

**Résultat** : 29,6 s → 19,4 s, deux exports (16:9 : 31 Mo, 9:16 : 44 Mo), QA à −15,9 LUFS sans avertissement.

## Étape par étape

| Étape | Commande | Durée | CPU moyen (cœurs occupés sur 4) | RAM de pointe (arbre) | RAM libre au plus bas | Temp. max | Écrit par l'étape | `work/` après |
|---|---|---|---|---|---|---|---|---|
| Ingest | `run` (début) | 51,9 s | ~3 | 677 Mio | | 98 °C | | |
| Transcription hybride (whisper + Parakeet, 57 mots, 96 % calés) | `run` (suite) | 101,8 s | ~3 | **1 988 Mio** | 2 250 Mio | 99 °C | | |
| *Total `run` (ingest + transcription + plan)* | | *154,3 s* | *2,9* | *1 988 Mio* | *2 250 Mio* | *99 °C* | *53 Mo* | *27 Mo* |
| Coupe | `cut --apply` | 40,5 s | 3,0 | 669 Mio | 3 417 Mio | 98 °C | 33 Mo | 46 Mo |
| Détourage (survol à 1 i/s) | `step matte` | 60,2 s | 1,8 | 2 179 Mio | 2 292 Mio | 100 °C | 10 Mo | 56 Mo |
| Beats (3 fenêtres de détourage plein cadence, proposition) | `step beats` | **417,5 s** | 2,5 | **3 007 Mio** | 2 397 Mio | 100 °C | 29 Mo | 85 Mo |
| Composition HyperFrames | `step compose` | **758,4 s** | 1,8 | 2 840 Mio | 3 823 Mio | 100 °C | 288 Mo | 287 Mo |
| Audio (−16 LUFS) | `step audio` | 9,5 s | 1,5 | 478 Mio | 5 056 Mio | 99 °C | 16 Mo | 303 Mo |
| Rendu Chrome, 2 formats | `step render` | **637,1 s** | 1,5 | 2 164 Mio | 3 031 Mio | 99 °C | 217 Mo | 447 Mo |
| QA (planches, loudness) | `step qa` | 28,6 s | 1,7 | 1 338 Mio | 7 493 Mio | 98 °C | 4 Mo | 452 Mo |
| **Total** | | **2 057 s ≈ 34 min** | | **3,0 Gio** | **2,25 Gio** | **100 °C** | | **452 Mo** |

Lecture : « CPU moyen » = (temps utilisateur + temps système) / durée, donc 2,9 veut dire que 2,9 threads sur 4
ont travaillé en continu. Pendant tout le montage, le CPU système est resté entre 80 et 95 % (contre 24 % au repos).
« Écrit par l'étape » vient de `File system outputs` de `time -v` : ce sont les fichiers du projet, pas les
fichiers temporaires effacés au passage. Les écritures totales sur le disque, temporaires et échange compris, ont été
nettement plus fortes (de l'ordre de 3 Go pendant la composition, mesurées sur `/proc/diskstats`, autres
applications comprises).

Le rendu détaillé : environ 5 min pour le 16:9 et 5 min 30 pour le 9:16, 1 seul worker. Avant chaque format,
HyperFrames calibre le nombre de workers en mesurant quelques images (environ 1,8 s par image au 95e centile
ici) : sur cette machine, il en garde un seul.

Taille finale de `work/mesure-cli` par dossier :

| Dossier | Taille | Contenu principal |
|---|---|---|
| `01-ingest` | 28 Mo | proxy et audio 16 kHz |
| `02-transcribe` | < 1 Mo | transcriptions whisper et Parakeet, alignement |
| `03-cut` | 19 Mo | plan de coupe, `cut.mp4` |
| `04-matte` | 67 Mo | détourage (survol et fenêtres) |
| `05-compose` | 176 Mo | projet HyperFrames, plaques, images |
| `06-audio` | 17 Mo | mixage |
| `07-render` | 144 Mo | images rendues et exports intermédiaires |
| `08-qa` | 4,5 Mo | planches contact, rapport |

Les exports finaux (`work/<projet>/07-render/<projet>_<format>.mp4`) : 31 Mo en 16:9, 44 Mo en 9:16 pour 19,4 s.

## Les caches, une fois pour toutes

Mesurés avec `du -sh ~/.cache/hyperframes/*` :

| Cache | Taille | Rôle |
|---|---|---|
| `whisper` | 1,6 Go | whisper.cpp compilé et le modèle large-v3-turbo |
| `parakeet` | 640 Mo | le modèle de minutage Parakeet |
| `optional` | 575 Mo | composants optionnels de HyperFrames |
| `history` | 690 Mo | historique des rendus HyperFrames (grossit à chaque rendu) |
| `chrome` | 261 Mo | chrome-headless-shell 152 |
| `background-removal` | 168 Mo | modèle U²-Net du détourage |
| `fonts` | 25 Mo | polices récupérées au premier rendu |

Au total, environ 4 Go. `history` grossit à chaque rendu (473 Mo en début de journée, 690 Mo le soir après une
dizaine de rendus) : on peut le vider sans risque quand aucun rendu ne tourne.

## Ce qui fait chauffer

| Étape | Pourquoi | Ce qu'on voit |
|---|---|---|
| **Composition** (12 min ici) | Chrome headless calcule les plaques et les animations, ffmpeg prépare les médias | 2 à 3 Go de RAM, 100 °C |
| **Rendu** (10 min pour deux formats) | Chrome capture chaque image (30 i/s, environ 1,8 s par image sur cette machine), ffmpeg encode | CPU système à 88 % même avec l'encodeur matériel |
| **Beats** (7 min) | détourage U²-Net en plein cadence sur les fenêtres où un texte passe derrière la personne | la plus forte pointe de RAM : 3 Go |
| **Transcription** (1 min 40) | whisper large-v3-turbo puis Parakeet, sur le CPU | 2 Go de RAM |
| **Détourage** (1 min) | U²-Net à 1 i/s | 2,2 Go de RAM |

Les autres étapes (ingest, coupe, audio, QA) durent moins d'une minute chacune.

## Configuration minimale et configuration conseillée

| | Minimale (mesurée : c'est la machine ci-dessus) | Conseillée (estimation) |
|---|---|---|
| Processeur | 4 threads (Core i5 de 7e génération) | 8 threads ou plus, récent |
| Mémoire | 8 Go au total (estimation : reelforge a pris jusqu'à 3 Go, le reste va au système et au navigateur) | 16 Go ou plus |
| Carte graphique | aucune : l'encodage se fait aussi sur le CPU | encodeur matériel (Intel VAAPI/QSV, NVIDIA NVENC, AMD AMF) |
| Disque libre | 5 Go pour les caches + environ 0,5 Go par court monté | SSD, 20 Go libres |
| Durée d'un court de 30 s | environ 35 min | non mesurée (nettement moins) |

La colonne « conseillée » n'a pas été mesurée ici. Les gains attendus viennent surtout du rendu, de la
composition et du détourage, qui profitent du nombre de cœurs et de leur vitesse.

## Alléger la charge

| Réglage | Commande | Effet |
|---|---|---|
| Rendre un seul format pendant les essais | `--formats 9x16` (`run`, `step render`) ou `formats: ["9x16"]` dans `studio_produce` | divise le rendu par deux (mesuré : 2 min 57 avec `--workers 1`, contre 10 min 37 pour deux formats) |
| Rendre en brouillon | `--quality draft` (`run`, `step render`) ou `quality: "draft"` dans `studio_produce` | **aucun gain de temps mesuré** sur cette machine (voir ci-dessous) |
| Forcer le CPU ou le GPU | `STUDIO_GPU=off` / `STUDIO_GPU=on` (par défaut `auto`) | `off` : rendu 48 % plus long ici ; garder `auto` |
| Fixer le nombre de workers | `--workers 1` ou `STUDIO_RENDER_WORKERS=1` | évite la calibration avant chaque format. Plus de workers n'aide pas sur 4 threads : mesure reprise de l'ancien README (même portable, court de 17 s) 1 worker 134 s, 2 workers 141 s, 3 workers 165 s, images identiques |
| Moteur de transcription | `--engine parakeet` ou `--engine whisper` (par défaut `hybrid`, les deux) | `parakeet` : transcription 6 fois plus rapide, texte moins juste |
| Éviter les mots derrière la personne | `behind: { enabled: false }` dans les overrides, ou ne pas choisir l'extra « Mots derrière moi » | évite les fenêtres de détourage plein cadence de l'étape beats |
| Laisser la machine respirer | brancher le secteur, poser le portable sur une surface dure, fermer le navigateur | la machine atteint 100 °C : le processeur baisse sa fréquence quand il chauffe |

### Les réglages mesurés

Mesurés le 2026-12-09 à 19:58–20:11, sur la même machine, sur le projet `mesure-cli` déjà composé (rendu du 9:16
seul, 19,4 s de vidéo) et sur une copie du même rush pour la transcription. Chaque commande lancée seule sous
`/usr/bin/time -v`.

| Réglage | Commande | Durée | CPU (cœurs sur 4) | RAM de pointe | Ce qu'on en retient |
|---|---|---|---|---|---|
| Rendu 9:16 `standard`, GPU, 1 worker | `node dist/cli.js step mesure-cli render --formats 9x16 --quality standard --workers 1 --force` | **2 min 57** | 1,3 | 2,1 Go | la référence |
| Même rendu, **CPU seul** | `STUDIO_GPU=off node dist/cli.js step mesure-cli render --formats 9x16 --quality standard --workers 1 --force` | 4 min 22 | 1,1 | 2,6 Go | le GPU intégré fait gagner **35 %** (capture 255 s contre 167 s) |
| Rendu 9:16 **`draft`**, GPU, 1 worker | `node dist/cli.js step mesure-cli render --formats 9x16 --quality draft --workers 1 --force` | 4 min 11 | 1,6 | 2,2 Go | **pas plus rapide** : capture 168 s contre 167 s ; les 74 s de plus viennent de la première extraction des vidéos sources pour ce réglage |
| Dans le montage complet (2 formats, workers `auto`) | `node dist/cli.js step mesure-cli render` | 10 min 37 | 1,5 | 2,2 Go | environ 5 min par format : extraction des vidéos et calibration des workers (75 à 94 s) comprises |
| Transcription **`--engine parakeet`** (ingest + transcription + plan) | `node dist/cli.js run rushs/mesure-parakeet.mp4 --style reel-dynamique --engine parakeet` | **1 min 04** | 3,3 | 1,5 Go | transcription en 17,4 s au lieu de 101,8 s, mais le texte est moins juste |
| Transcription `hybrid` (défaut), pour comparer | `node dist/cli.js run rushs/mesure-cli.mp4 --style reel-dynamique` | 2 min 34 | 2,9 | 2,0 Go | whisper donne le texte, Parakeet le minutage |

Ce que change le moteur Parakeet seul sur ce rush : 59 mots au lieu de 57, « Non, attends » entendu « Non à temps »
(dans une prise coupée, donc sans effet ici), et un plan de 18,6 s au lieu de 19,4 s. Sur un rush où une marque ou
une URL compte, le temps gagné se reperd en corrections (`studio fix`).

En résumé, sur un petit portable : **un seul format pendant les essais** et **`--workers 1`** font gagner du temps ;
`draft` n'en fait pas gagner au rendu ; `STUDIO_GPU=off` en fait perdre ; `--engine parakeet` divise la transcription
par six au prix de la justesse du texte.


## Ce qui n'a pas été mesuré

- Une machine récente, une carte NVIDIA (CUDA, NVENC) ou un Mac.
- Un rush long (plus d'une minute) ou un montage multi-rushs : les temps de composition et de rendu croissent avec
  la durée de la vidéo finale, ceux de la transcription avec la durée des rushs.
- La qualité `high`.
- L'usure du disque sur de nombreux montages.

Voir aussi : [Tokens et coûts](Tokens-et-coûts) pour ce que coûte l'agent, et [Pipeline](Pipeline) pour le rôle de
chaque étape.
