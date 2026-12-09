> **Dans ce chapitre** : les trois façons de décider à quoi ressemble une vidéo, de la plus simple à la plus fine.
> Un **style** fixe le rendu. Une **recette** ajoute un brief pour l'agent et des réglages propres. Une
> **référence** mesure une vidéo que vous aimez pour en reproduire l'énergie. Et comment créer votre propre style.

```
           style (styles/*.yaml)
             + overrides de la recette ou du questionnaire
             + overrides mesurés sur une référence (--like)
             + overrides propres au projet (project.json)
           = le style effectif du projet, validé avant chaque étape
```

Les fichiers de style partagés ne sont **jamais** modifiés pour une vidéo : tout réglage propre à un projet est
rangé dans `work/<projet>/project.json` et fusionné par-dessus.

## Les styles

Trois styles sont livrés dans `styles/` :

| Style | Pour | Rendu |
|---|---|---|
| `cinematic` | storytelling, témoignage, contenu premium | rythme posé, sous-titres éditoriaux qui montent mot par mot (mot clé en serif italique), un mot espacé derrière le sujet, étalonnage contrasté, grain, letterbox 2.39 en 16:9 |
| `tech-explainer` | tutoriel, démo produit, explication | sous-titres en pastille (le mot dit passe sur une pastille de couleur), panneaux et compteurs en monospace, callouts sur les étapes et les pièges, étalonnage propre, léger zoom aux coupes |
| `reel-dynamique` | TikTok, Reels, Shorts nerveux | coupes serrées, zoom alterné à chaque coupe, sous-titres de deux mots en capitales qui claquent au centre, jusqu'à trois mots géants derrière le sujet, bruitages marqués |

`studio_list_styles` (CLI : `studio styles`) les liste avec leurs réglages. Si vous ne nommez pas de style, l'agent
en propose un d'après le contenu et continue sauf objection de votre part.

### Les quatre looks de sous-titres

| `captions.look` | Rendu | Références |
|---|---|---|
| `bold` | blanc épais, contour noir, le mot prononcé passe en couleur d'accent et rebondit | Hormozi, MrBeast |
| `pill` | le mot prononcé saute sur une pastille de couleur | la tendance des Reels en 2026 |
| `editorial` | sobre, le mot clé en serif italique plus grand | documentaire, premium |
| `minimal` | blanc épais, contour fin, sans couleur | « minimalisme dynamique » |

Et quatre animations (`captions.animation`) : `pop` (le groupe surgit), `slam` (chaque mot éclate quand il est dit),
`rise` (chaque mot monte quand il est dit), `karaoke` (tous les mots affichés en grisé, allumés quand ils sont
dits).

## Créer votre style

1. Copiez le style le plus proche :

   ```bash
   cp styles/tech-explainer.yaml styles/mon-style.yaml
   ```

2. Changez `name: mon-style`, puis les clés voulues. La première ligne du fichier
   (`# yaml-language-server: $schema=./style.schema.json`) donne l'autocomplétion et la validation dans VS Code
   et les éditeurs compatibles. Toutes les clés sont décrites dans la [référence des styles](Styles-recettes-et-références).

3. Vérifiez qu'il est valide :

   ```bash
   node dist/cli.js styles
   node dist/cli.js doctor      # la ligne « styles » signale un YAML invalide
   ```

4. Essayez-le sur un rush **court** avant un vrai projet, et regardez la planche contact.

Exemple : un style chaud pour des vlogs, à partir de `cinematic`.

```yaml
# yaml-language-server: $schema=./style.schema.json
name: vlog-chaud
description: Vlog posé, couleurs chaudes, sous-titres éditoriaux.
colors:
  accent: "#ffb347"
rhythm:
  minPause: 0.5
  keep: 0.18
captions:
  look: editorial
  animation: rise
  keyFont: Playfair Display
  keyItalic: true
look:
  grade: warm-daylight
  grain: 0.15
  vignette: 0.2
audio:
  musicDb: -24
```

Les clés absentes prennent leur valeur par défaut, pas celle du style que vous avez copié : copiez le fichier
entier si vous voulez partir d'un style complet.

**Polices** : utilisez celles que HyperFrames embarque (Inter, Montserrat, Oswald, League Gothic, Archivo Black,
Playfair Display, JetBrains Mono, Poppins…). Une autre police demande un `@font-face` vers un fichier local.

## Les recettes

Une recette est **un montage validé, gardé pour les suivants**. C'est un fichier `recipes/<nom>.yaml` qui contient :

- un **brief** pour l'agent (`prompt`), avec ce qu'il faut soigner pour ce genre de vidéo ;
- un **style** et des **overrides** ;
- des **formats** ;
- une **structure** attendue, pour les vidéos à plusieurs rushs.

Trois recettes sont livrées :

| Recette | Style | Formats | Pour |
|---|---|---|---|
| `demo-produit` | tech-explainer | 9:16 | montrer un site, une appli, une méthode ; visage en bulle au-dessus de l'écran |
| `reel-viral` | reel-dynamique | 9:16 | court et nerveux, pour TikTok, Reels, Shorts |
| `storytelling` | cinematic | 16:9 + 9:16 | raconter, rythme posé, image soignée |

**Utiliser une recette** :

- **avec un agent** : « monte rushs/demo.mp4 avec la recette demo-produit ». Dans Claude Code, chaque recette est
  aussi une commande : `/mcp__studio__demo-produit`. D'autres clients affichent les prompts MCP dans leur propre
  menu ;
- **en CLI** : `node dist/cli.js run rushs/demo.mp4 --recipe demo-produit`.

**Enregistrer une recette** : quand un montage vous plaît, dites-le à l'agent. Il appelle
`studio_recipe_save { project, name, prompt }` avec un brief écrit d'après ce que vous avez aimé et ce que vous avez
fait corriger. En CLI :

```bash
node dist/cli.js recipe-save mon-projet ma-recette --title "Ma démo" --description "Démo d'appli en 9:16"
```

Elle apparaît aussitôt dans `studio_recipes`. Elle devient un prompt MCP au **prochain démarrage du serveur**,
c'est-à-dire au redémarrage de votre client.

## Le questionnaire

Vous ne savez pas quoi choisir ? Le questionnaire (`recipes/questionnaire.yaml`) pose sept questions à choix
multiples et en déduit une recette ajustée :

| Question | Effet |
|---|---|
| type de vidéo | choisit la recette (démo, reel, storytelling, annonce) |
| plateforme | choisit les formats (9:16, 16:9, les deux) |
| ton (énergique, posé, professionnel) | densité et intensité des effets, emojis |
| sous-titres (gras, pastille, éditorial, minimal, aucun) | look et animation des sous-titres |
| rythme de coupe (serré, naturel, laisser respirer) | `rhythm.minPause` et `rhythm.keep` |
| ce que vous avez filmé | face caméra, écran, plusieurs rushs (assemblage) |
| extras | mots derrière, profondeur 3D, effets CapCut |

**Avec un agent** : prompt `questionnaire` (Claude Code : `/mcp__studio__questionnaire`) ou « pose-moi le
questionnaire studio ». L'agent pose toutes les questions en une fois, vous montre le résultat
(`studio_recipe_preview`), puis lance le montage. **En CLI** :

```bash
node dist/cli.js run rushs/demo.mp4 --answers '{"type":"Reel viral","ton":"Énergique","plateforme":"Les deux"}'
```

Les clés sont les `id` des questions, les valeurs les `label` des options (une liste pour les questions à choix
multiple). Pour ajouter une question ou une option, éditez `recipes/questionnaire.yaml` : chaque option peut fixer
`recipe`, `formats` et des `overrides` de style.

## Les références : monter comme une vidéo que vous aimez

Vous avez vu un reel dont le rythme vous plaît ? studio le **mesure**, sur votre machine, sans modèle et sans rien
envoyer :

```bash
node dist/cli.js reference rushs/reel-que-j-aime.mp4
```

Il lit l'image en vignettes grises de 96 px et détecte :

| Mesure | Comment |
|---|---|
| coupes par seconde | une différence qu'aucun mouvement n'explique, ou un pic d'une image 2 à 5 fois au-dessus du niveau local |
| flashs blancs, stroboscopes | un saut de luminosité qui revient |
| zoom punchs, escaliers de zooms | une différence soudaine qu'un changement d'échelle d'au moins 4 % explique |
| secousses, whip pans | un mouvement global rapide, une transition sur plusieurs images |
| look | luminosité, saturation, contraste, letterbox |

Il en déduit des **overrides de style** qui reproduisent cette énergie, avec la raison de chacun, et une image par
plan. Il ne lit pas les sous-titres (pas d'OCR) : regardez ces images pour choisir le look de sous-titres
vous-même.

```bash
# monter un rush avec l'énergie de la référence
node dist/cli.js run rushs/demo.mp4 --style reel-dynamique --like rushs/reel-que-j-aime.mp4

# ou en faire une recette
node dist/cli.js reference rushs/reel-que-j-aime.mp4 --save-recipe comme-ce-reel --style reel-dynamique
```

**Avec un agent** : « monte rushs/demo.mp4 comme rushs/reel-que-j-aime.mp4 ». L'agent appelle `studio_reference`,
regarde les images, choisit le look de sous-titres, puis crée le projet avec `like`. À la QA, des avertissements
« Énergie » comparent les coupes et les effets par 10 s du rendu à ceux de la référence.

Limite connue : un basculement plein cadre, comme un colour pop en noir et blanc ou un titre géant, est compté comme
une coupe.

## Régler un seul projet

Pour changer un réglage sur une vidéo sans toucher au style partagé, éditez le champ `overrides` de
`work/<projet>/project.json`. Il a la même structure qu'un fichier de style :

```json
{
  "name": "budget",
  "style": "reel-dynamique",
  "overrides": {
    "captions": { "look": "pill" },
    "effects": { "maxPer10s": 1 }
  }
}
```

Relancez ensuite les étapes concernées : `compose`, `audio`, `render`, `qa` pour un réglage visuel ou sonore ;
`studio cut` puis la suite pour un réglage de `rhythm`. L'agent peut faire cette modification pour vous.



## Référence des clés de style

Un style est un fichier YAML dans `styles/`, validé par `StyleSchema` ([`src/lib/style.ts`](https://github.com/Cheikh-Nakamoto/reelforge/blob/main/src/lib/style.ts)).
Le schéma JSON `styles/style.schema.json` en est tiré (`npm run schema`) et donne l'autocomplétion dans les éditeurs.
Les mêmes clés servent dans les `overrides` d'une recette, du questionnaire, d'un assemblage ou d'un projet.

Toute clé absente prend la valeur par défaut indiquée ici. Les tailles en pixels s'entendent pour un petit côté de
1080 px.

### En-tête

| Clé | Type | Défaut | Sens |
|---|---|---|---|
| `name` | chaîne | obligatoire | nom du style, identique au nom de fichier |
| `description` | chaîne | `""` | une phrase, affichée par `studio styles` |

### `fonts`

Familles embarquées par HyperFrames, appelées par leur nom : Inter, Montserrat, Oswald, League Gothic,
Archivo Black, Playfair Display, JetBrains Mono, Poppins… Toute autre police demande un `@font-face` vers un
fichier local.

| Clé | Défaut | Sens |
|---|---|---|
| `caption` | `Montserrat` | police des sous-titres |
| `captionWeight` | `800` | graisse des sous-titres |
| `behind` | `League Gothic` | police des mots derrière |
| `behindWeight` | `400` | graisse des mots derrière |
| `graphic` | `Inter` | police des graphiques |

### `colors`

Couleurs CSS (`#rrggbb`, `rgba(…)`).

| Clé | Défaut | Sens |
|---|---|---|
| `text` | `#ffffff` | texte des sous-titres |
| `accent` | `#ffd400` | couleur d'accent : mot prononcé, mot clé, pastille, graphiques |
| `stroke` | `rgba(0,0,0,0.55)` | contour du texte |
| `behind` | `#ffffff` | mots derrière |
| `panel` | `rgba(10,10,10,0.78)` | fonds des panneaux et des boîtes |

### `rhythm` : la coupe

| Clé | Défaut | Sens |
|---|---|---|
| `silenceDb` | `auto` | seuil de silence en dB, ou `auto` : mesuré sur le bruit de fond du rush (recommandé) |
| `minPause` | `0.35` | les pauses plus longues (s) sont resserrées |
| `keep` | `0.12` | respiration gardée de chaque côté d'une pause resserrée (s) |
| `removeFillers` | `true` | retirer les hésitations (« euh », « bah »…) |
| `removeRetakes` | `true` | retirer les prises ratées et les reprises annoncées |

### `captions` : les sous-titres

| Clé | Défaut | Sens |
|---|---|---|
| `enabled` | `true` | afficher les sous-titres |
| `maxWords` | `3` | mots par groupe (1–8) |
| `maxChars` | `18` | un groupe se ferme avant ce nombre de caractères : une ligne, lue d'un coup d'œil |
| `breakPause` | `0.15` | une pause au moins aussi longue (s) ouvre un nouveau groupe |
| `uppercase` | `false` | capitales |
| `look` | `bold` | `bold` (blanc épais, contour noir, le mot dit passe en accent), `pill` (le mot dit sur une pastille), `editorial` (mot clé en serif italique, plus grand), `minimal` (blanc, contour fin, sans couleur) |
| `animation` | `pop` | `pop` (le groupe surgit), `slam` (chaque mot éclate quand il est dit), `rise` (chaque mot monte), `karaoke` (mots grisés allumés quand ils sont dits) |
| `size` | `80` | taille en px ; +15 % en portrait |
| `stack` | `true` | le mot clé sur sa propre ligne quand il ouvre ou ferme le groupe |
| `keyFont` | police des sous-titres | police du mot clé |
| `keyItalic` | `false` | mot clé en italique (look éditorial) |
| `highlightActive` | `true` | marquer le mot en train d'être dit |
| `box` | `false` | fond plein derrière chaque groupe (`colors.panel`), lisible sur n'importe quelle image |
| `position` | `low` | `low` (poitrine, tiers inférieur) ou `mid` (centre, style reel) |
| `emphasis` | `1.3` | facteur de taille du mot clé de chaque groupe (1–1,8 ; 1 = désactivé) |
| `emojis` | `false` | un emoji contextuel au-dessus d'un groupe quand un mot l'appelle (💰 prix, ⏱️ minutes, 🌐 site…) |

### `behind` : les mots derrière le sujet

| Clé | Défaut | Sens |
|---|---|---|
| `enabled` | `true` | activer les mots derrière |
| `max` | `2` | nombre maximal par vidéo (0–3) |
| `hold` | `1.6` | durée à l'écran (s) |
| `minGap` | `5` | écart minimal entre deux mots derrière (s) |
| `animation` | `slam` | `slam`, `rise`, `track` (lettres qui se resserrent), `flip` |
| `size` | `0.34` | hauteur de capitale maximale, en part de la hauteur du cadre (le placement peut réduire) |
| `hideCaptions` | `false` | masquer les sous-titres pendant un mot derrière : le grand mot devient le sous-titre |
| `coverage` | `0.4` | part du mot que le sujet doit cacher, mesurée sur le détourage (0,1–0,7 ; 0,3–0,5 se lit le mieux) |

### `mograph` : les graphiques

| Clé | Défaut | Sens |
|---|---|---|
| `enabled` | `true` | activer les graphiques |
| `minGap` | `3` | écart minimal entre deux graphiques (s) |
| `triggers` | `[]` | lexique : `{ words: [...], kind: callout\|underline\|badge\|list, label? }` ; mots en minuscules, accents ignorés |
| `numbers` | `true` | un nombre dit déclenche un compteur |
| `contextual` | `true` | graphiques tirés de la phrase : carte question, barre d'URL, A contre B, définition, appel à l'action en fin de vidéo |
| `hook` | `false` | un titre sur les premières secondes, tiré des mots forts de la première phrase |

Exemple de lexique :

```yaml
mograph:
  triggers:
    - { words: [attention, piège, erreur], kind: callout, label: "⚠ Piège" }
    - { words: [étape, ensuite, enfin], kind: list }
```

### `motion` : la caméra et le mouvement

| Clé | Défaut | Sens |
|---|---|---|
| `punchIn` | `1.06` | léger zoom sur les mots derrière et les graphiques (1–1,3 ; 1 = aucun) |
| `jumpZoom` | `1` | cadrage alterné à chaque coupe, un plan large puis un serré (1–1,3) : masque le saut d'une coupe face caméra |
| `depth` | `0` | profondeur du motion design (0 plat, 1 fort) : entrées en rotation 3D, titres et mots derrière extrudés |
| `blur` | `false` | flou de mouvement façon After Effects sur ce qui bouge vite ; allonge le rendu |
| `drift` | `1` | lente poussée sur chaque plan, alternativement avant et arrière (1–1,12 ; 1 = désactivé) |
| `ease` | `power3.out` | courbe d'animation GSAP par défaut |

### `scenes` : la typographie plein écran

| Clé | Défaut | Sens |
|---|---|---|
| `max` | `0` | nombre de phrases fortes passées en typographie cinétique plein écran (0–5 ; 0 = désactivé) |
| `minGap` | `8` | écart minimal entre deux scènes (s) |
| `background` | `gradient` | `gradient` (dégradé animé aux couleurs du style) ou `dark` |

### `frame` : les cadres réduits

| Clé | Défaut | Sens |
|---|---|---|
| `reduceOn` | `none` | `mographs` réduit la vidéo en carte pendant les compteurs, listes et callouts ; `none` jamais |
| `cardScale` | `0.74` | largeur de la carte, en part du cadre (0,4–0,95) |
| `bubbleScale` | `0.36` | largeur de la bulle, en part du cadre (0,2–0,5) |
| `radius` | `44` | rayon des coins en px (0–120) |
| `device` | `false` | enregistrements d'écran dans un téléphone 3D flottant |
| `stage` | `#0d1117` | couleur de fond derrière un cadre réduit sans B-roll |

### `effects` : les effets

| Clé | Défaut | Sens |
|---|---|---|
| `maxPer10s` | `2` | effets au plus sur n'importe quelle fenêtre de 10 s (0–6), colour pop exclu ; au-delà de 3, l'œil ne suit plus |
| `strongWord` | `none` | sur les mots forts : `zoomPunch`, `shake`, `both`, `none` |
| `cuts` | `none` | sur les coupes : `flash`, `whip`, `glitch`, `mix` (les trois tour à tour), `none` |
| `cutEvery` | `3` | seule une coupe utilisable sur N reçoit l'effet (1–10) |
| `lightLeaks` | `0` | light leaks chauds répartis sur la vidéo (0–5) |
| `colorPop` | `false` | le monde passe en noir et blanc pendant un mot derrière, le sujet garde ses couleurs |
| `rgbSplit` | `false` | séparation RVB sur chaque zoom punch et secousse (cuite par FFmpeg) |
| `ladder` | `0` | escaliers de zooms (paliers francs) en ouverture des N plus longs plans (0–4) |
| `keywords` | `[]` | mots dits qui déclenchent un effet : `{ words: [...], kind: shake\|zoomPunch\|flash\|glitch\|rgbSplit\|strobe }` |
| `intensity` | `1` | amplitude des secousses, taille des punchs, force des flashs (0,2–2) |

Deux effets qui pilotent la même couche ne se chevauchent jamais : caméra (secousse, zoom punch, whip, escalier),
surimpression (flash, stroboscope), effets cuits (glitch, RGB split).

### `look` : l'étalonnage

Cuit par FFmpeg, avec la même chaîne sur la vidéo, le sujet détouré et le fond flou.

| Clé | Défaut | Sens |
|---|---|---|
| `grade` | `none` | `deep-contrast`, `clean-studio`, `bright-pop`, `muted-editorial`, `warm-daylight`, `mono-clean`, `none` |
| `gradeIntensity` | `0.8` | force de l'étalonnage (0–1) |
| `vignette` | `0` | vignettage (0–1) |
| `grain` | `0` | grain déterministe (0–1) |
| `letterbox` | `0` | bandes noires à ce rapport sur les exports paysage (par exemple `2.39`) ; 0 = aucune |

### `audio` : le son

| Clé | Défaut | Sens |
|---|---|---|
| `denoise` | `true` | débruitage de la voix |
| `lufs` | `-16` | volume intégré visé |
| `music` | `auto` | `auto` (premier morceau de `assets/music/`), un nom de fichier, ou `none` |
| `musicDb` | `-22` | niveau de la musique (dB) |
| `duckDb` | `10` | atténuation supplémentaire de la musique pendant la voix (dB) |
| `sfx` | `true` | bruitages |
| `sfxDb` | `-14` | niveau des bruitages (dB) |
