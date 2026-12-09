```bash
node dist/cli.js <commande> [arguments] [options]
```

Le binaire s'appelle `studio` dans `package.json`. Après un `npm link` dans le dossier studio, vous pouvez taper
`studio <commande>` partout. Pour le développement, `npm run dev -- <commande>` lance les sources TypeScript
directement, sans compiler.

Les journaux vont sur la sortie d'erreur (stderr). Chaque commande qui touche un projet est aussi ajoutée à
`work/<projet>/events.jsonl` ([tableau de bord](Tableau-de-bord)). `studio --help` affiche le résumé.

## Commandes

| Commande | Rôle |
|---|---|
| [`run`](#run) | pipeline complet d'un rush |
| [`cut`](#cut) | lire, corriger, appliquer le plan de coupe |
| [`fix`](#fix) | corriger des mots mal entendus |
| [`step`](#step) | (re)lancer une étape |
| [`status`](#status) | état d'un projet |
| [`assemble`](#assemble) | plusieurs rushs en une vidéo |
| [`reference`](#reference) | mesurer une vidéo de référence |
| [`recipes`](#recipes) | lister les recettes |
| [`recipe-save`](#recipe-save) | garder un projet comme recette |
| [`tickets`](#tickets) | tickets d'un projet |
| [`assets`](#assets) | chercher et garder des vidéos (Pixabay) et des sons (Freesound) libres |
| [`serve`](#serve) | tableau de bord |
| [`styles`](#styles), [`projects`](#projects), [`doctor`](#doctor) | listes et vérification |

---

### `run`

```bash
studio run <rush> --style <nom> [options]
studio run <rush> --recipe <recette> [options]
studio run <rush> --answers '<json>' [options]
```

Lance le pipeline complet. Le premier passage **s'arrête au plan de coupe** tant qu'il n'est pas approuvé. Relancez
la même commande après `studio cut <projet> --apply` : elle reprend où elle s'était arrêtée et va jusqu'aux exports
et à la QA.

| Option | Sens | Défaut |
|---|---|---|
| `--style <nom>` | style | — |
| `--recipe <nom>` | recette (style, overrides, formats) | — |
| `--answers '<json>'` | réponses au questionnaire, par exemple `'{"ton":"Posé"}'` | — |
| `--like <vidéo>` | monter avec l'énergie d'une vidéo de référence | — |
| `--name <nom>` | nom du projet | tiré du nom de fichier |
| `--engine hybrid\|parakeet\|whisper` | moteur de transcription | `hybrid` |
| `--language <iso>` | whisper : langue | `fr` |
| `--model <nom>` | whisper : modèle | `large-v3-turbo` |
| `--approve-cut` | approuve le plan de coupe sans relecture | — |
| `--formats 16x9,9x16` | formats | les deux, ou ceux de la recette |
| `--quality draft\|standard\|high` | qualité du rendu | `standard` |
| `--workers N\|auto` | workers Chrome au rendu | choisi par HyperFrames |
| `--repropose` | recalcule les beats même s'ils existent | — |

### `cut`

```bash
studio cut <projet> [--remove w1,w2] [--restore w3] [--apply [--force]]
```

Sans option, affiche le plan de coupe. `--remove` et `--restore` le corrigent (les corrections s'accumulent).
`--apply` l'approuve et rend `cut.mp4` ; `--force` le rend à nouveau même s'il est en cache.

### `fix`

```bash
studio fix <projet> "mal entendu=correct" ["autre=correction" …]
```

Corrige des mots dans la transcription du projet. Sous-titres et graphiques reprennent la correction au prochain
calcul des beats.

### `step`

```bash
studio step <projet> <matte|beats|compose|audio|render|qa> [--formats 9x16] [--force] [--quality …] [--workers N]
```

Lance une étape seule. `beats` (re)propose le motion design, `--force` ignore le cache. Après une modification de
`beats.json` ou d'un style : `compose`, puis `render`, puis `qa`.

### `status`

```bash
studio status <projet>
```

Étapes en cache et état du plan de coupe.

### `assemble`

```bash
studio assemble <spec.yaml> [--approve-cut] [--formats …] [--like <vidéo>] [--quality …]
```

Plusieurs rushs en une vidéo. Le premier passage prépare les parties et s'arrête aux coupes non relues. Format de
la spécification : [Assembler plusieurs rushs](Multi-rushs-et-longs-montages#la-spécification).

### `reference`

```bash
studio reference <vidéo> [--save-recipe <nom> --style <base>]
```

Mesure une vidéo de référence et affiche les réglages qui la reproduisent. `--save-recipe` en fait une recette sur
le style `--style`.

### `recipes`

```bash
studio recipes
```

### `recipe-save`

```bash
studio recipe-save <projet> <nom> [--title "…"] [--description "…"]
```

### `tickets`

```bash
studio tickets <projet>                                   # tableau
studio tickets <projet> --next                            # prochain ticket prêt, en entier
studio tickets <projet> --propose                         # découpage par défaut (garde les tickets faits)
studio tickets <projet> --close <id> --result "…"         # fermer
studio tickets <projet> --close <id> --status ouvert --reprise "…"   # laisser ouvert avec une reprise
```

### `assets`

```bash
studio assets <projet> search video <mots…>               # plans vidéo sur Pixabay (mots-clés en anglais)
studio assets <projet> search sound <mots…>               # sons sur Freesound (CC0, CC BY)
studio assets <projet> pick <id> [--note "…"]             # télécharger un résultat de la dernière recherche
```

Seuls les mots de la recherche quittent la machine ; les licences non réutilisables sont écartées. `pick` télécharge
le média une fois dans `work/<projet>/assets/` et l'inscrit dans `work/<projet>/assets.json` avec sa licence et la
ligne d'attribution. Il faut `PIXABAY_KEY` pour les vidéos et `FREESOUND_KEY` pour les sons (clés gratuites).

### `serve`

```bash
studio serve [--port 4600]
```

Tableau de bord sur `http://127.0.0.1:<port>`, en lecture seule.

### `styles`

Liste les styles.

### `projects`

Liste les projets de `work/`.

### `doctor`

Vérifie la chaîne d'outils et donne la commande qui répare chaque manque. Le code de sortie vaut 1 si un contrôle
obligatoire échoue, ce qui permet de l'utiliser dans un script. Voir
[Installer](Installation#6-vérifier-avec-doctor).

## Scripts

| Script | Rôle |
|---|---|
| `scripts/fetch-sfx.sh` | télécharge la bibliothèque de bruitages CC0 dans `assets/sfx/` |
| `scripts/make-fixture.sh <vidéo>` | fabrique un rush de test (voix Piper) |
| `scripts/ticket-loop.sh <projet>` | exécute les tickets d'un projet, une session `claude -p` par ticket |
| `scripts/mcp-e2e.ts` | pilote tout le pipeline par le serveur MCP, comme un agent (`npm run e2e -- <rush>`) |
| `scripts/style-schema.ts` | régénère `styles/style.schema.json` (`npm run schema`) |

## Scripts npm

| Commande | Rôle |
|---|---|
| `npm run build` | compile `src/` dans `dist/` |
| `npm run typecheck` | vérification des types sans compiler |
| `npm test` | tests (`node:test`) |
| `npm run dev -- <commande>` | la CLI depuis les sources |
| `npm run mcp` | le serveur MCP depuis les sources |
| `npm run schema` | régénère le schéma JSON des styles |
| `npm run fixture` | `scripts/make-fixture.sh` |
| `npm run e2e -- <rush>` | test de bout en bout par MCP |

## Variables d'environnement

| Variable | Effet |
|---|---|
| `STUDIO_WORK_DIR` | dossier des projets (défaut : `<studio>/work`) |
| `STUDIO_RENDER_WORKERS` | workers Chrome au rendu (`--workers` le fixe pour la commande) |
| `HYPERFRAMES_BROWSER_PATH` | Chrome à utiliser pour le rendu |
| `TICKET_LOOP_CLAUDE_ARGS` | options ajoutées à chaque session de `scripts/ticket-loop.sh` |
| `STUDIO_GPU` | `auto` (défaut) utilise un GPU s'il est utilisable, `off` force le CPU, `on` force aussi le GL matériel de Chrome |
| `PIXABAY_KEY`, `FREESOUND_KEY` | clés des recherches de `assets` |

## `assets` : exemples réels

La commande (décrite plus haut) cherche des plans vidéo sur **Pixabay** et des sons sur **Freesound** ; voir la
décision 25 dans [Architecture](Architecture#les-décisions-en-une-ligne-chacune).

Il faut une clé gratuite par service, dans l'environnement : `PIXABAY_KEY` (pixabay.com/api/docs) pour les vidéos,
`FREESOUND_KEY` (freesound.org/apiv2/apply) pour les sons. Sans clé :

```text
$ node dist/cli.js assets mesure-cli search video bureau
✗ PIXABAY_KEY absente de l'environnement (clé gratuite sur pixabay.com/api/docs)
```

Recherche de vidéos (colonnes : id, durée, taille, mots-clés, auteur, licence). Les mots-clés de Pixabay sont en
anglais : « bureau » ne renvoie rien, « office laptop » si.

```text
$ node dist/cli.js assets mesure-cli search video office laptop
10822	12s	960x540	keyboard, typing, finger, hand, computer, laptop, 	Coverr-Free-Footage	Pixabay Content License
273921	8s	960x540	education, laptop, technology, work, office, keybo	DespiertaYa	Pixabay Content License
273927	18s	960x540	reading, education, laptop, technology, work, offi	DespiertaYa	Pixabay Content License
…
```

Recherche de sons :

```text
$ node dist/cli.js assets mesure-cli search sound whoosh
112838	11.0769s		Whoosh_22.wav	Dymewiz	https://creativecommons.org/licenses/by/4.0/
112837	11.0769s		Whoosh_21.wav	Dymewiz	https://creativecommons.org/licenses/by/4.0/
…
```

Choisir un résultat de **la dernière recherche** : le média est téléchargé une fois dans `work/<projet>/assets/` et
inscrit dans `work/<projet>/assets.json` avec sa licence et la ligne d'attribution à créditer :

```text
$ node dist/cli.js assets mesure-cli pick 273921 --note "plan de coupe bureau"
/home/moi/reelforge/work/mesure-cli/assets/pixabay-273921.mp4
Vidéo de DespiertaYa sur Pixabay (https://pixabay.com/videos/id-273921/)
```

Erreurs : `rien à choisir : lance d'abord studio assets <projet> search …` si aucune recherche n'a été faite,
`id … absent de la dernière recherche` si l'id vient d'une recherche plus ancienne.

## Sorties réelles

Relevées le 2026-12-09 sur le projet de mesure `mesure-cli` (rush de 29,6 s, style `reel-dynamique`).

### `status`

```text
$ node dist/cli.js status mesure-cli
{
  "project": "mesure-cli",
  "meta": { "name": "mesure-cli", "source": "/home/moi/reelforge/rushs/mesure-cli.mp4", "style": "reel-dynamique",
            "createdAt": "2026-12-09T17:49:05.099Z" },
  "steps": [
    { "step": "ingest", "done": true, "seconds": 51.9, "finishedAt": "2026-12-09T17:49:57.016Z" },
    { "step": "transcribe", "done": true, "seconds": 101.8, "finishedAt": "2026-12-09T17:51:38.834Z" },
    { "step": "cut", "done": true, "seconds": 39.3, "finishedAt": "2026-12-09T17:52:18.956Z" },
    …
  ]
}
```

`seconds` est la durée de chaque étape : c'est la façon la plus simple de savoir ce qui prend du temps sur votre
machine (comparez avec [Performances et charge machine](Performances-et-charge-machine)).

### `cut`

```text
$ node dist/cli.js cut mesure-cli
# Plan de coupe

Durée source **29.6 s** → montée **19.4 s** (10.2 s retirées, 10 plans). Statut : **appliqué**.

## Texte

Les mots ~~barrés~~ sont retirés. `‖` marque une coupe de silence.

Aujourd'hui, je vais vous montrer comment monter une vidéo. ‖ La première chose, c'est le son. ~~Le~~ ~~budget~~ ~~est~~ ~~de~~ ~~30.~~ ~~Non,~~ ~~attends,~~ ~~je~~ ~~recommence.~~ Le budget est de 50 euros par mois.
…
```

### `tickets`

Sans option, la commande affiche le tableau des tickets du projet. studio écrit ces tickets au fil du pipeline
(ici dès la fin de la transcription, à 17:51) :

```text
$ node dist/cli.js tickets mesure-cli
# Tickets

Écrit par studio à partir des fichiers des tickets, qui sont la source : ne pas éditer ce tableau à la main.

| # | Ticket | Statut | Dépend de |
|---|---|---|---|
| 0001 | [Revue du plan de coupe](0001-cut.md) | ouvert | — |
| 0002 | [Motion design : revue des beats](0002-beats.md) | ouvert | 0001 |
| 0003 | [Rendu et QA du 9x16](0003-produce.md) | ouvert | 0002 |
| 0004 | [Rendu et QA du 16x9](0004-format-16x9.md) | ouvert | 0003 |
```

### `styles` et `recipes`

```text
$ node dist/cli.js styles
cinematic	Rythme posé, sous-titres serif qui montent mot à mot, un seul mot derrière le sujet en capitales espacées, étalonnage contrasté, grain et bandes 2.39 en 16:9.
reel-dynamique	Reel nerveux : coupes serrées, zooms alternés à chaque coupe, sous-titres 2 mots en capitales au centre, jusqu'à 3 mots géants derrière le sujet, couleurs vives et SFX marqués.
tech-explainer	Explication claire : sous-titres en boîte, panneaux et compteurs en monospace, pastilles sur les mots-clés (étapes, pièges, notions), image propre et légers zooms aux coupes.

$ node dist/cli.js recipes
demo-produit	tech-explainer	9x16	Montrer un site, une appli ou une méthode, clairement, avec le visage en bulle sur l'écran.
reel-viral	reel-dynamique	9x16	Court et nerveux, pour TikTok, Reels et Shorts.
storytelling	cinematic	16x9+9x16	Raconter une histoire, rythme posé, image soignée.
```

## Options qui allègent la machine

| Option | Commandes | Effet |
|---|---|---|
| `--formats 9x16` | `run`, `assemble`, `step render` | un seul format au lieu de deux |
| `--quality draft\|standard\|high` | `run`, `step render` | `draft` pour juger un montage, `high` pour la livraison |
| `--workers N\|auto` | `run`, `assemble`, `step render` | nombre de navigateurs de capture au rendu |
| `--engine parakeet\|whisper\|hybrid` | `run` | moteur de transcription (`hybrid` par défaut) |
| `--force` | `step` | refaire une étape même si son cache est à jour |
| `STUDIO_GPU=off\|on\|auto` | toutes | forcer le CPU, forcer le GPU, ou détecter (défaut) |

Les mesures de ces réglages sont sur [Performances et charge machine](Performances-et-charge-machine#alléger-la-charge).
