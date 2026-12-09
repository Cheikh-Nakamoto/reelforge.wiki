> **Pour qui** : vous voulez modifier studio, corriger un bug ou ajouter une fonctionnalité. Cette page donne la
> carte du code. Les **raisons** des choix sont dans les décisions numérotées de [CLAUDE.md](https://github.com/Cheikh-Nakamoto/reelforge/blob/main/CLAUDE.md), le
> journal des décisions du projet : lisez-les avant de revenir sur l'une d'elles.

## Les principes

1. **Pas de LLM dans studio.** Chaque étape a une heuristique déterministe par défaut et écrit un fichier lisible
   et modifiable. Le LLM du client relit ces fichiers par MCP. Une nouvelle fonctionnalité apporte une heuristique
   et un artefact modifiable, jamais un appel de modèle (décision 2).
2. **Deux façades, les mêmes fonctions.** `src/mcp.ts` et `src/cli.ts` appellent `src/pipeline.ts` et les modules
   d'étapes ; aucune logique métier ne vit dans les façades.
3. **Tout est local.** FFmpeg pour l'image et le son, HyperFrames pour la composition et le rendu, des modèles en
   cache local. Chaque processus enfant tourne sans télémétrie (décision 17).
4. **Un cache par étape.** Relancer ne refait que ce qui a changé.
5. **La logique pure est testée.** `cutplan.ts`, `beats.ts` et `html.ts` sont des fonctions pures, et leurs tests
   n'ont besoin d'aucun média.

## La carte

```
src/
├── mcp.ts              serveur MCP (stdio) : outils, prompts, journal des appels
├── cli.ts              ligne de commande
├── pipeline.ts         orchestration : création, reprise, arrêt au plan de coupe, QA, tickets
├── jobs.ts             jobs d'arrière-plan pour MCP (un seul en cours par projet)
├── assembly.ts         plusieurs rushs → un projet joint (03-cut/ synthétique, transitions xfade)
├── recipes.ts          recettes et questionnaire → style + overrides + formats + brief
├── reference.ts        mesure d'une vidéo de référence → overrides ; comparaison d'énergie en QA
├── tickets.ts          découpage d'un projet en tickets, prochain ticket, fermeture
├── dashboard.ts        tableau de bord local (127.0.0.1, sans dépendance, plages HTTP)
├── events.ts           journal events.jsonl
├── doctor.ts           vérification de la chaîne d'outils
├── lib/
│   ├── exec.ts         processus enfants (environnement sans télémétrie), appel de HyperFrames
│   ├── ffmpeg.ts       mesures EBU R128, aides FFmpeg
│   ├── project.ts      dossiers de projet, manifestes, cache, codeOf
│   ├── style.ts        StyleSchema (zod), chargement et fusion des overrides
│   ├── words.ts        normalisation, lexiques français (hésitations, reprises, mots vides)
│   ├── align.ts        alignement whisper / Parakeet (LCS sur mots normalisés)
│   ├── frames.ts       lecture d'images en niveaux de gris basse résolution
│   ├── sfx.ts          catalogue mesuré des bruitages (attaque, crête, niveau)
│   └── markup.ts       aides partagées par les générateurs HTML
└── steps/
    ├── ingest.ts       normalisation du rush
    ├── transcribe.ts   Parakeet, whisper.cpp, hybride
    ├── cutplan.ts  ◆   plan de coupe : silences, prises, hésitations, segments (pur)
    ├── cut.ts          proposition, corrections, application (rendu de cut.mp4)
    ├── matte.ts        survol 1 i/s, détourage des fenêtres, stabilité, subject.webm
    ├── placement.ts    taille et hauteur d'un mot derrière sur le vrai détourage
    ├── beats.ts    ◆   proposition du motion design (pur) et BeatsSchema
    ├── captions.ts     groupes et mots clés des sous-titres
    ├── contextual.ts   graphiques tirés de la phrase (question, URL, A/B, définition, CTA, titre)
    ├── effects.ts      choix des effets sous budget de densité
    ├── compose.ts      beats → compositions, lint, check
    ├── html.ts     ◆   génération de la page HyperFrames (pure) : deux piles de caméra, timeline GSAP
    ├── stage.ts        scènes de typographie cinétique
    ├── look.ts         chaîne d'étalonnage FFmpeg commune à toutes les couches
    ├── audio.ts        débruitage, compression, musique, ducking, bruitages, loudnorm
    ├── render.ts       rendu HyperFrames, mux du son, métadonnées, reçu
    └── qa.ts           planches contact, mesures, avertissements
```

◆ : modules purs, couverts par des tests unitaires.

## Le flux de données

```
rush ─ingest─▶ source.mp4, audio16k.wav
     ─transcribe─▶ words.json ──────────────┐
     ─cut (cutplan.ts)─▶ cutplan.json ◀──── relecture (remove / restore)
     ─cut (apply)─▶ cut.mp4, words.json recalés
     ─matte─▶ matte.json (boîte, tête), puis fenêtres à pleine cadence
     ─compose (beats.ts…)─▶ beats.json ◀─── relecture (studio_beats set)
     ─compose (html.ts…)─▶ 16x9/, 9x16/ (HTML + GSAP), couches étalonnées
     ─audio─▶ mix.wav
     ─render─▶ <projet>_<format>.mp4 + receipt.json
     ─qa─▶ sheet_<format>.png, qa.json ◀─── relecture (planches)
```

## Le cache

Chaque étape écrit un `manifest.json` avec l'empreinte de ses entrées et de ses paramètres.

- **cut, compose, audio, render** ajoutent l'empreinte de **leur propre code source** (`codeOf`) : modifier le code
  les relance automatiquement.
- **ingest, transcribe, matte** ne le font pas, volontairement, car elles coûtent des dizaines de minutes. Si vous
  changez leur sortie, **augmentez leur `version` à la main** dans le module (`ingest.ts`, `transcribe.ts`,
  `matte.ts`).
- Les fenêtres de détourage sont indexées sur la vidéo coupée dont elles viennent.

## Le contrat HyperFrames

Les points qui ont déjà causé des bugs (le détail est dans [CLAUDE.md](https://github.com/Cheikh-Nakamoto/reelforge/blob/main/CLAUDE.md#hyperframes-contract-the-parts-that-bit-us)) :

- une seule timeline GSAP en pause, enregistrée sous `window.__timelines["main"]` ; ni `Date.now()`, ni hasard
  non graine ;
- les éléments minutés portent `class="clip"`, `data-start` et `data-duration` ; ne jamais animer leur
  `visibility` ;
- pas de `fromTo` répété sur une même cible : un `set` de base, puis des `to` ;
- le sujet détouré ne doit jamais être à l'intérieur de l'élément de la vidéo, sinon le mot derrière passe devant
  le visage (décision 6) ;
- étalonnage, grain et effets de pixels de la vidéo passent par FFmpeg, jamais par des filtres CSS (décisions 8, 14
  et 20) ;
- GSAP est copié depuis `node_modules` dans chaque projet, jamais chargé depuis un CDN.

## Les tests

```bash
npm run typecheck && npm test
```

| Tests | Besoin |
|---|---|
| `cutplan`, `beats`, `html`, `captions`, `contextual`, `effects`, `placement`, `align`, `silences`, `recipes`, `reference`, `sfx`, `tickets`, `assembly`, `dashboard` | aucun média |
| `mcp.test.ts` | `npm run build` d'abord (il lance `dist/mcp.js`) |
| `npm run e2e -- rushs/test-synth.mp4` | un rush ; pilote tout le pipeline par MCP, comme un agent |

Après une modification de `html.ts`, `matte.ts`, `audio.ts` ou `render.ts`, rendez un rush court
(`scripts/make-fixture.sh`) et **regardez** la planche contact, ainsi qu'une image pleine résolution d'un mot
derrière (recadrez sur la tête).

## Où ajouter quoi

| Vous voulez… | Où | À ne pas oublier |
|---|---|---|
| une clé de style | `src/lib/style.ts` (avec un commentaire de doc) | `npm run schema`, la [référence des styles](Styles-recettes-et-références) |
| un style | `styles/<nom>.yaml` | une planche contact des deux formats dans la PR |
| un type de graphique | `src/steps/contextual.ts` ou `beats.ts`, le rendu dans `html.ts` | une heuristique plus un champ éditable dans `beats.json`, des tests |
| un effet | `src/steps/effects.ts`, le rendu dans `html.ts` ou cuit par FFmpeg | les couches ne se chevauchent pas, le budget par 10 s |
| un outil MCP | `src/mcp.ts`, en appelant une fonction de `pipeline.ts` ou d'une étape | la même chose en CLI, `skills/studio/SKILL.md`, la [référence MCP](MCP) |
| une langue | `src/lib/words.ts` (lexiques) | tests sur `cutplan` |
| une dépendance ou un modèle | `package.json` | une licence compatible avec la redistribution non commerciale, `THIRD_PARTY.md` ; pas de code GPL lié dans le processus, pas de poids CC BY-NC |

## Pour aller plus loin

- [CLAUDE.md](https://github.com/Cheikh-Nakamoto/reelforge/blob/main/CLAUDE.md) : les 22 décisions et leurs raisons, le contrat HyperFrames, les règles de travail.
- [CONTRIBUTING.md](https://github.com/Cheikh-Nakamoto/reelforge/blob/main/CONTRIBUTING.md) : la checklist avant une PR et la licence des contributions (signature
  `git commit -s`).
- [GLOSSARY.md](https://github.com/Cheikh-Nakamoto/reelforge/blob/main/GLOSSARY.md) : le vocabulaire du domaine.
- [THIRD_PARTY.md](https://github.com/Cheikh-Nakamoto/reelforge/blob/main/THIRD_PARTY.md) : chaque composant tiers et sa licence.

## Les diagrammes

### Deux façades, un seul cœur

```mermaid
flowchart LR
  subgraph Clients
    A[Agent MCP<br/>Claude Code, Codex, Cursor…]
    H[Terminal]
  end
  A -- stdio JSON-RPC --> M[src/mcp.ts<br/>22 outils + prompts]
  H --> C[src/cli.ts<br/>commande studio]
  M --> J[src/jobs.ts<br/>un job par projet]
  J --> P[src/pipeline.ts]
  C --> P
  P --> S[src/steps/*<br/>une étape par module]
  S --> L[src/lib/*<br/>exec, ffmpeg, cache, style, mots]
  L --> T[(FFmpeg · HyperFrames · Chrome<br/>Parakeet · whisper.cpp · U²-Net)]
  P --> W[(work/&lt;projet&gt;/NN-étape/<br/>manifest.json = clé de cache)]
  M --> E[src/events.ts<br/>events.jsonl]
  C --> E
  D[src/dashboard.ts<br/>127.0.0.1:4600] --> W
  D --> E
```

### Le pipeline et ses deux portes de revue

```mermaid
flowchart LR
  R[rush.mp4] --> I[1 ingest<br/>FFmpeg]
  I --> TR[2 transcribe<br/>whisper.cpp + Parakeet]
  TR --> CP[3 cut<br/>cutplan.ts]
  CP -->|porte 1 : plan de coupe| AG1{{agent / humain}}
  AG1 -->|remove / restore / apply| CUT[cut.mp4]
  CUT --> MA[4 matte<br/>survol 1 i/s]
  MA --> BE[5a beats<br/>beats.ts + détourage des fenêtres]
  BE -->|relecture des beats| AG2{{agent}}
  AG2 --> CO[5b compose<br/>html.ts · lint · check]
  CO --> AU[6 audio<br/>−16 LUFS]
  AU --> RE[7 render<br/>Chrome headless]
  RE --> QA[8 qa<br/>planches contact]
  QA -->|porte 2 : planches| AG3{{agent / humain}}
  AG3 -->|corrections, 3 tours max| CO
```

### Qui consomme quoi

```mermaid
flowchart TB
  subgraph Agent["Agent (tokens, chez le fournisseur du modèle)"]
    a1[lire le plan de coupe]
    a2[relire beats.json]
    a3[regarder les planches]
    a4[interroger studio_status]
  end
  subgraph Local["Machine locale (0 token)"]
    l1[ingest · FFmpeg]
    l2[transcription · whisper.cpp, Parakeet]
    l3[détourage · U²-Net]
    l4[rendu · Chrome headless]
    l5[mixage · FFmpeg]
  end
  Agent <-->|MCP stdio| Local
```

Les chiffres mesurés de chaque côté sont dans [Tokens et coûts](Tokens-et-coûts) et
[Performances et charge machine](Performances-et-charge-machine).

## Les modules ajoutés depuis la carte de `docs/architecture.md`

La carte plus haut date d'avant le pack 3D (décision 23), le GPU (décision 24) et la recherche de médias
(décision 25). Ces modules existent aussi dans `src/` :

| Module | Rôle | Décision, ticket |
|---|---|---|
| `lib/gpu.ts` | détection locale du GPU (`nvidia-smi`, `lspci`, `/dev/dri`, `ffmpeg -encoders`) ; `planGpu` est pur ; `STUDIO_GPU=auto\|off\|on` | 24 |
| `lib/media.ts` | recherche Pixabay (vidéos) et Freesound (sons CC0/CC-BY) ; seuls les mots partent ; choix écrit dans `assets.json` | 25 |
| `lib/nudge.ts` | la courbe « nudge » de `cut-the-curve` (rampe, élan, queue) pour les glissements de groupe | — |
| `steps/rig.ts` | la caméra 3D (`.rig` > `.rigcam`) autour d'une scène, d'un graphique ou d'un téléphone : orbit, crane, dolly, truck | 23 |
| `steps/orbit.ts` | le léger tour (≤ ±2°) de la plaque, du mot derrière et du détouré pendant un mot derrière | ticket 0054 |
| `steps/plate.ts` | la plaque : le décor sans le sujet, trou comblé par FFmpeg | ticket 0054 |
| `steps/transitions.ts` | transitions 3D des scènes de typographie : `cube`, `flip`, `stack`, `portal` | ticket 0013 |
| `steps/cards.ts` | l'espace de cartes : cartes d'interface en profondeur, une caméra qui va de l'une à l'autre | ticket 0015 |
| `steps/browser.ts` | le navigateur 3D : un enregistrement d'écran dans une fenêtre de bureau, cadres de survol | ticket 0014 |
| `steps/cursor.ts` | curseur surdimensionné et frappe réaliste (pur, testé) | — |
| `steps/product.ts` | le plan produit : l'appli sur un téléphone éclairé comme un film de lancement | ticket 0017 |
| `steps/seams.ts` | le registre des coutures (`ledger.json`) lu par la porte `seam-gate` en QA | ticket 0008 |

Chacun a son fichier de test dans `test/` (`gpu`, `media`, `rig`, `orbit`, `transitions`, `cards`, `browser`,
`cursor`, `product`, `seams`).

## Les décisions, en une ligne chacune

Le détail et les raisons sont dans [CLAUDE.md](https://github.com/Cheikh-Nakamoto/reelforge/blob/main/CLAUDE.md#decisions-and-why).
Lisez la décision avant d'y toucher.

| # | Décision |
|---|---|
| 1 | HyperFrames plutôt que Remotion, version figée `0.8.188` |
| 2 | aucun LLM dans studio : heuristique déterministe + fichier éditable |
| 3 | transcription hybride : les mots de whisper, les temps de Parakeet |
| 4 | les coupes tombent dans des silences mesurés contre le bruit de fond du rush |
| 5 | détourer seulement là où ça se voit (survol 1 i/s, fenêtres des mots derrière) |
| 6 | deux piles de caméra ; le détouré n'est jamais dans l'élément de la vidéo |
| 7 | les mots derrière sont placés sur le vrai détourage (~40 % caché) |
| 8 | l'étalonnage est cuit par FFmpeg, identique sur chaque couche |
| 9 | assemblages et cadres réduits (carte, bulle) |
| 10 | motion design contextuel, cinétique, 3D CSS |
| 11 | du « badass » sur CPU : dépenser du temps, pas du GPU |
| 12 | observable : `events.jsonl` + tableau de bord |
| 13 | recettes plutôt que prompts dans le code |
| 14 | les effets gardent le détouré calé |
| 15 | le son est mixé hors de HyperFrames |
| 16 | provenance : métadonnée de licence + `receipt.json` |
| 17 | rien ne quitte la machine (télémétrie coupée) |
| 18 | sous-titres au canon des formats courts |
| 19 | les références sont mesurées, pas imitées par un modèle |
| 20 | effets cuits, sons mesurés |
| 21 | la qualité avant le temps de rendu |
| 22 | un long montage se fait en tickets |
| 23 | pack 3D : CSS d'abord, Three.js seulement pour le produit |
| 24 | un GPU est utilisé s'il existe, jamais exigé |
| 25 | Pixabay et Freesound pour la recherche de médias (exception assumée à la 17) |
