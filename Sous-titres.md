Deux façons de sous-titrer existent autour de reelforge :

1. **les sous-titres de studio**, générés par le pipeline à l'étape `compose` et réglés par le style. C'est le cas
   par défaut ;
2. **le skill `sous-titres-the-take`**, une chaîne à part (fichier `.ass` incrusté par FFmpeg) pour un look de
   bande-annonce : mots en capitales qui apparaissent un par un à côté de la tête et la suivent. Il ne fait pas
   partie du dépôt reelforge : c'est un skill Claude Code du dépôt Moun-Skill, installé dans `~/.claude/skills/`.

---

## 1. Les sous-titres de studio

### Le canon : des sous-titres de format court, pas de télévision

Décision 18 de [CLAUDE.md](https://github.com/Cheikh-Nakamoto/reelforge/blob/main/CLAUDE.md#decisions-and-why) :

- **2 à 3 mots** par groupe, sur une seule ligne, 80 à 100 px pour un petit côté de 1080 px ;
- une **typo épaisse** avec un contour `paint-order` (pas de boîte) et **une** couleur d'accent ;
- une **coupure franche** entre groupes, aux pauses, virgules et fins de proposition, jamais sur un article ;
- **un mot clé** par groupe au plus (plus grand, en accent, il rebondit), et au plus un toutes les 1,2 s : un mot clé
  dans chaque groupe clignotait ;
- dans une animation `pop`, tous les mots du groupe sont visibles dès son début : un mot clé qui attendait son
  instant laissait un trou dans la ligne.

Côté doctrine de motion (`captions-overlay`), les sous-titres sont le **rail** : chaque mot gardé, mot pour mot, le
mot clé comme accent. Les mots derrière sont l'**embed** : le pic rare, 1 à 3 par vidéo. Les sous-titres sont une
couche **posée par-dessus** le film : on ne réserve pas de bande en bas en remontant le contenu.

### Les quatre looks et les quatre animations

| `captions.look` | Rendu | Références |
|---|---|---|
| `bold` | blanc épais, contour noir, le mot prononcé passe en couleur d'accent et rebondit | Hormozi, MrBeast |
| `pill` | le mot prononcé saute sur une pastille de couleur | la tendance des Reels en 2026 |
| `editorial` | sobre, le mot clé en serif italique plus grand | documentaire, premium |
| `minimal` | blanc épais, contour fin, sans couleur | « minimalisme dynamique » |

| `captions.animation` | Rendu |
|---|---|
| `pop` | le groupe surgit d'un coup |
| `slam` | chaque mot éclate quand il est dit |
| `rise` | chaque mot monte quand il est dit |
| `karaoke` | tous les mots sont affichés en grisé, puis s'allument quand ils sont dits |

Le look de chaque style livré : `reel-dynamique` → `bold` + `slam`, 2 mots en capitales au centre ;
`tech-explainer` → `pill` ; `cinematic` → `editorial` + `rise`. Le questionnaire choisit aussi le look (question
« sous-titres » : *Gras qui claque*, *Pastille qui suit la voix*, *Éditorial*, *Minimal*, *Aucun*).

### Les réglages (`captions:` dans un style ou des overrides)

| Clé | Défaut | Sens |
|---|---|---|
| `enabled` | `true` | afficher les sous-titres |
| `maxWords` | `3` | mots par groupe (1–8) |
| `maxChars` | `18` | un groupe se ferme avant ce nombre de caractères |
| `breakPause` | `0.15` | une pause au moins aussi longue (s) ouvre un nouveau groupe |
| `uppercase` | `false` | capitales |
| `look` | `bold` | voir plus haut |
| `animation` | `pop` | voir plus haut |
| `size` | `80` | taille en px ; +15 % en portrait |
| `stack` | `true` | le mot clé sur sa propre ligne quand il ouvre ou ferme le groupe |
| `keyFont` | police des sous-titres | police du mot clé |
| `keyItalic` | `false` | mot clé en italique |
| `highlightActive` | `true` | marquer le mot en train d'être dit |
| `box` | `false` | fond plein derrière chaque groupe (`colors.panel`) |
| `position` | `low` | `low` (tiers inférieur) ou `mid` (centre, style reel) |
| `emphasis` | `1.3` | facteur de taille du mot clé (1–1,8 ; 1 = désactivé) |
| `emojis` | `false` | un emoji contextuel au-dessus d'un groupe (💰 prix, ⏱️ minutes, 🌐 site…) |

Polices : `fonts.caption` (défaut `Montserrat`) et `fonts.captionWeight` (`800`). Les polices embarquées par
HyperFrames s'appellent par leur nom ; une autre demande un `@font-face` vers un fichier local. Les emojis demandent
la police Noto Color Emoji (`sudo apt install fonts-noto-color-emoji`), sinon ils s'affichent en carrés.

Toutes les clés de style : [Référence des clés](Styles-recettes-et-références#référence-des-clés-de-style).

### Changer les sous-titres d'un seul projet

Dans `work/<projet>/project.json`, sans toucher au style partagé :

```json
{ "overrides": { "captions": { "look": "pill", "animation": "karaoke", "maxWords": 2 } } }
```

Puis `node dist/cli.js step <projet> compose`, `render`, `qa` (ou `studio_step` par MCP).

### Relire les sous-titres dans `beats.json`

Chaque groupe est une entrée de `captions[]` :

```json
{ "id": "cap0", "start": 0.1, "end": 0.833, "emphasis": 0, "emoji": "🎬",
  "words": [{ "id": "w0", "text": "Aujourd'hui,", "start": 0, "end": 0.78 },
            { "id": "w1", "text": "je", "start": 0.8, "end": 0.853 }] }
```

Ce que l'agent vérifie (règles du skill `studio`) :

- un mot clé (`emphasis`, l'index du mot dans le groupe) et un emoji par groupe au plus, jamais d'emoji sur une
  phrase grave ou triste ;
- des groupes de 2 à 3 mots ; on ne fusionne qu'un mot resté seul qui se lit mal ;
- une coquille isolée se corrige dans le `text` du mot, **jamais ses temps** ;
- une marque, une URL ou un nom mal entendus partout se corrigent une fois dans la transcription :
  `studio_fix_words { project, replace: { "khemrafa.clic": "xewxew.click" } }`, puis `studio_beats propose` ;
- aucun sous-titre ne joue sous une scène de typographie ni pendant sa sortie : un groupe qui commence là n'est pas
  composé, donc vérifiez qu'un mot dit en fin de scène n'est pas resté sans sous-titre ;
- sur un téléphone 9:16 (enregistrement d'écran), les sous-titres peignent par-dessus l'écran : un clic du curseur
  doit tomber au-dessus ou en dessous de la bande des sous-titres.

### Sous-titres et mots derrière

Un mot derrière est placé au-dessus des sous-titres, sur le vrai détourage (décision 7). Avec
`behind.hideCaptions: true`, les sous-titres disparaissent pendant un mot derrière et le grand mot devient le
sous-titre.

---

## 2. Le skill `sous-titres-the-take`

Un look tiré de la bande-annonce française de *The Take* (Netflix), mesuré image par image : chaque mot apparaît
à sa place, passe du flou au net en environ 0,17 s, en **MAJUSCULES** Archivo Condensed Black, **sans fond**,
**à côté de la tête**, et le texte **suit la tête** à chaque image ; les punchlines sont en orange (`#FFA026`). Pas
de rebond, de zoom ni de glissement : la sobriété fait le style.

![Avant / après : un rush téléphone, sous-titré avec sous-titres-the-take](images/sous-titres-the-take-avant-apres.gif)

*Démo du 2026-12-09 : les 14 premières secondes d'un rush téléphone portrait (la dernière phrase, en anglais, est
gardée telle quelle), chaîne par défaut du skill, une punchline en orange. [Vidéo avec le son](https://github.com/Cheikh-Nakamoto/Moun-Skill/blob/main/plugins/02-design-creative/skills/sous-titres-the-take/example/demo/demo-the-take.mp4)
(réservée à l'équipe : Moun-Skill est un dépôt privé).*

Temps chronométrés sur cette démo (horloge murale, machine de mesure i5-7200U, pendant qu'un autre montage occupait aussi le
processeur, donc des majorants) :

| Étape du skill | Temps pour 14 s de vidéo 1080×1920 |
|---|---|
| whisper.cpp large-v3-turbo (`-ml 1 -sow`) | 1 min 48 s |
| `track_face.py` (YuNet, 350 échantillons, visage trouvé à 100 %) | 22 s |
| `make_take_ass.py` | moins d'une seconde |
| `burn.sh` (libass + x264, environ 3,8 i/s) | 1 min 52 s |

### Où il vit

Le skill est versionné dans le dépôt de skills **Moun-Skill**, privé et réservé à l'équipe
([`plugins/02-design-creative/skills/sous-titres-the-take`](https://github.com/Cheikh-Nakamoto/Moun-Skill/tree/main/plugins/02-design-creative/skills/sous-titres-the-take))
et s'installe pour Claude Code dans `~/.claude/skills/sous-titres-the-take/` :

```
~/.claude/skills/sous-titres-the-take/
├── SKILL.md                la chaîne complète et ses réglages
├── fonts/                  ArchivoCondensed-Black.ttf, ArchivoSemiCondensed-Black.ttf, licence OFL
├── reference/              style-spec.md (mesures), planches d'images, la bande-annonce de référence
├── scripts/                whisper_to_words.py, refine_words.py, track_face.py, track_head.py,
│                           make_take_ass.py, burn.sh
└── example/                words.json, track.json, groupes.json, take.ass d'un test 9:16 de 29 s
```

Il n'est **pas** livré avec reelforge. Les scripts sont en Python standard (Pillow pour mesurer le texte), avec FFmpeg, libass et
whisper.cpp ; le suivi de visage utilise OpenCV (YuNet) dans un environnement Python à part.

**Police.** La bande-annonce utilise très probablement Netflix Sans, réservée à Netflix : ne téléchargez pas les
copies qui circulent. Archivo Condensed Black (OFL, utilisable en publicité) est l'équivalent libre retenu parmi
11 polices comparées.

### Le brancher sur un montage reelforge

Le skill travaille sur une vidéo au format final (`master.mp4`) et produit un `.ass` incrusté **après** le rendu.
Avec reelforge :

1. coupez les sous-titres de studio pour ce projet, pour ne pas avoir deux couches de texte :
   `"overrides": { "captions": { "enabled": false } }` dans `project.json`, puis `compose`, `render` ;
2. prenez les mots déjà minutés et recalés sur la coupe : `work/<projet>/03-cut/words.json` est déjà au format du
   skill, ce qui évite l'étape whisper ;
3. suivez la chaîne du skill sur `work/<projet>/07-render/<projet>_9x16.mp4`.

### La chaîne, pas à pas

`S=~/.claude/skills/sous-titres-the-take/scripts`, à lancer dans un dossier `travail/` à côté de la vidéo.

1. **Voix → mots minutés** (inutile avec reelforge, voir plus haut) :
   ```bash
   ffmpeg -i master.mp4 -ar 16000 -ac 1 voix16k.wav
   W=~/.cache/hyperframes/whisper
   $W/whisper.cpp/build/bin/whisper-cli -m $W/models/ggml-large-v3-turbo.bin -l fr -ml 1 -sow -oj -of asr -f voix16k.wav
   python3 $S/whisper_to_words.py asr.json -o words-brut.json
   python3 $S/refine_words.py words-brut.json voix16k.wav -o words-recales.json
   ```
   whisper.cpp est celui que reelforge a compilé dans `~/.cache/hyperframes/whisper/`. Il ne connaît pas le wolof :
   il sert alors au minutage, et le texte est recalé sur le script à la main.
2. **Corriger le texte** dans `words.json`, sans toucher au minutage. `. ! ? …` ferme un groupe ; `, ; :` en ferme
   un s'il a au moins 2 mots ; `**` ouvre et ferme une punchline (`"**C'est"` … `"test.**"`), affichée en orange
   et seule dans son groupe ; un mot vidé (`""`) est ignoré.
3. **Suivi du visage** (YuNet, 25 i/s, environ 1 s de calcul par seconde de vidéo d'après le skill), texte épinglé au
   milieu des yeux :
   ```bash
   PY=~/.cache/sous-titres-the-take/venv/bin/python
   $PY $S/track_face.py master.mp4 -o track.json
   ```
   Repli sans visage visible : suivi de la tête par détourage, 12 i/s, environ 30 s de calcul CPU par seconde de
   vidéo d'après le skill (`python3 $S/track_head.py master.mp4 -o track.json --fps 12 --keep .`).
4. **Générer le `.ass`** :
   ```bash
   python3 $S/make_take_ass.py --words words.json --video master.mp4 --track track.json -o take.ass --dump groupes.json
   ```
5. **Incruster** : `$S/burn.sh master.mp4 take.ass sortie.mp4` (environ 6 i/s en 1080×1920 d'après le skill : le
   flou libass est coûteux).
6. **Contrôler** : aucun mot sur le visage, lisible sur fond clair, punchlines assez longues, dernier groupe
   entier. Pour extraire une image d'une vidéo filtrée par `ass`, gardez les horodatages (forme donnée par le
   skill : `ffmpeg -ss T -copyts -i …`), sinon le filtre voit t = 0 et l'image sort sans sous-titres.

Les durées « d'après le skill » viennent de son SKILL.md ; celles du tableau plus haut ont été mesurées sur la démo.

### Réglages utiles (`make_take_ass.py --help`)

| Option | Défaut | Quand la changer |
|---|---|---|
| `--size` | 0,085 × largeur | 16:9 : environ 0,045 |
| `--side` | auto | forcer `left`, `right`, `above`, `below`, ou `fixed` avec `--anchor x,y` |
| `--pin` | `yeux` | `nez` (plus mobile), `tete` (seul choix avec un suivi par détourage) |
| `--motion` | `epingle` | `epingle` : collé à la tête à écart constant ; `fixe` : immobile ; `derive` : jugé raté |
| `--no-shadow` / `--shadow` | `0x70` | halo sombre, renforcé automatiquement sur fond clair |
| `--color` / `--accent` | `FFFFFF` / `FFA026` | une autre charte |
| `--max-words` / `--max-chars` | 4 / 22 | des groupes plus courts pour un rythme plus nerveux |

Placement automatique : côté le plus libre, puis l'autre côté, puis au-dessus de la tête, puis sous le menton ;
3 lignes au plus sur le côté, 2 au-dessus ou en dessous ; zone sûre de 6 % sur les côtés, 9 % en haut, 16 % en
bas (interfaces TikTok et Reels).

### Pièges connus

- u2net détoure parfois un objet du décor : `track_head.py` ne garde que la plus grande zone détourée ;
- whisper `-ml 1` colle les pauses aux mots ; `refine_words.py` les retire grâce à l'énergie de la voix ;
- `Fontname` doit rester `Archivo Condensed Black` et `fontsdir` pointer vers `fonts/` (ce que fait `burn.sh`).

## Lequel choisir ?

| Besoin | Choix |
|---|---|
| un reel, une démo, un tuto : sous-titres lisibles, mot clé, emojis | studio (`bold`, `pill`, `editorial`, `minimal`) |
| un look bande-annonce, sobre, texte qui suit la tête | `sous-titres-the-take` |
| une langue que les lexiques de studio ne couvrent pas (wolof) | `sous-titres-the-take`, texte recalé sur le script |
| aucun texte | `captions.enabled: false` |
