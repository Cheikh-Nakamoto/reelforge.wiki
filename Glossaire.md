Les mots du domaine, tels qu'ils servent dans les outils, les fichiers et cette documentation. La source anglaise
est [GLOSSARY.md](https://github.com/Cheikh-Nakamoto/reelforge/blob/main/GLOSSARY.md) ; les décisions et leurs
raisons sont dans [CLAUDE.md](https://github.com/Cheikh-Nakamoto/reelforge/blob/main/CLAUDE.md#decisions-and-why).

> **reelforge ou studio ?** Le dépôt s'appelle **reelforge**. Le paquet npm, la commande (`studio`, ou
> `node dist/cli.js`), le serveur MCP (`studio`) et ses outils (`studio_*`) s'appellent **studio**. C'est le même
> logiciel.

## Le montage

| Terme | Sens | À éviter |
|---|---|---|
| **rush** | une vidéo source, telle qu'elle sort de la caméra ou de l'enregistreur d'écran | « clip », « source » pour le fichier ; « footage » désigne l'image du rush dans une composition |
| **projet** | le travail sur un rush (ou un assemblage), rangé dans `work/<projet>/` ; son nom vient du nom du fichier, en minuscules avec des tirets | — |
| **étape** | un des huit stades du pipeline : ingest, transcribe, cut, matte, compose, audio, render, qa | « ticket », « job » |
| **plan de coupe** | la liste des mots gardés et retirés, avec la raison de chaque coupe (`cutplan.md`) | — |
| **plan** (au sens montage) | un morceau continu de rush conservé entre deux coupes | — |
| **prise** (take) | une tentative de dire une phrase ; la dernière prise complète est gardée | — |
| **beats** | le plan de motion design (`beats.json`) : sous-titres, mots derrière, graphiques, scènes, effets, bruitages | — |
| **mot derrière** | un grand mot posé entre le fond et la personne détourée ; la tête passe devant | — |
| **matte** (détourage) | le masque alpha de la personne | — |
| **fenêtre** | l'intervalle de temps autour d'un mot derrière, détouré à pleine cadence | « window » dans le sens du navigateur 3D |
| **style** | un fichier `styles/*.yaml` : polices, couleurs, rythme, sous-titres, effets, étalonnage, son | — |
| **overrides** | des réglages de style propres à un projet, posés par-dessus le style sans le modifier | — |
| **recette** | un montage validé gardé pour les suivants : brief pour l'agent, style, overrides, formats, structure | — |
| **questionnaire** | sept questions à choix multiples qui choisissent et ajustent une recette | — |
| **référence** | une vidéo que vous aimez, mesurée pour en reproduire l'énergie (`--like`) | — |
| **partie** | un rush à l'intérieur d'un assemblage, avec sa propre coupe relue | — |
| **assemblage** | plusieurs parties jointes en une seule vidéo | — |
| **cadre réduit** | la vidéo réduite en **carte** (place pour un graphique) ou en **bulle** (au-dessus d'un B-roll) | — |
| **porte de revue** | un point où le montage attend une validation : le plan de coupe, les planches contact de QA | — |
| **planche contact** | une image par export, une vignette par seconde, horodatée (`08-qa/sheet_<format>.png`) | — |
| **tour de correction** | une passe de corrections après une QA, terminée par un nouveau rendu et une nouvelle QA (trois au plus) | — |

## La 3D

| Terme | Sens | À éviter |
|---|---|---|
| **rig** | l'enveloppe en perspective (`.rig` > `.rigcam`) autour d'une scène, d'un graphique ou d'un téléphone, que bouge un mouvement de caméra (`orbit`, `crane`, `dolly`, `truck`) ; il n'enveloppe jamais le rush | « caméra » : c'est la pile `.cam` du rush |
| **plaque** (plate) | le décor sans le sujet (`remove-background -b`, trou comblé par FFmpeg, `plate.ts`) | — |
| **orbite** (orbit) | le léger tour (≤ ±2°) de la plaque, du mot derrière et du détouré pendant un mot derrière, la plaque 80 px derrière le détouré | — |
| **espace de cartes** (card space) | des cartes d'interface à des profondeurs différentes, un flou de profondeur de champ, une caméra qui arrive sur chacune ; compte pour un des 3 effets 3D | « rig » |
| **navigateur** (browser) | l'alternative « fenêtre de bureau » au téléphone pour un enregistrement d'écran, avec ses **cadres de survol** (`hovers`) | « window » |
| **plan produit** (product shot) | un enregistrement d'écran sur un téléphone éclairé comme un film de lancement (`product.ts`) | « produit » pour un objet physique : non pris en charge |
| **bascule** (turn) | la transition 3D entre le rush et une scène de typographie, comme deux faces d'un solide (`cube`, `flip`, `stack` ; `portal` est la traversée en Z) | — |

## Le travail de l'agent

| Terme | Sens | À éviter |
|---|---|---|
| **ticket** | une unité de travail calibrée pour une session d'agent neuve : son contexte, ses dépendances, ses conditions de fin (« Terminé quand ») et, une fois fermé, son résultat | « tâche », « job », « étape » |
| **ticket checkpoint** | un ticket qui attend la réponse de l'utilisateur, en général à une porte de revue ; une boucle s'y arrête | — |
| **boucle de tickets** | la session qui exécute les tickets d'un projet l'un après l'autre, chacun dans un contexte neuf, sans en faire aucun elle-même | — |
| **job** | un calcul lancé en arrière-plan par le serveur MCP ; l'agent le suit avec `studio_status` | « ticket » |
| **skill** | un fichier d'instructions pour l'agent : `skills/studio/SKILL.md` lui apprend à monter | — |

## Le son et l'image

| Terme | Sens |
|---|---|
| **LUFS** | unité de volume perçu ; studio vise −16 LUFS intégrés, la cible des réseaux sociaux |
| **dBTP** | crête vraie ; studio la garde sous −1 dBTP |
| **ducking** | baisser la musique quand la voix parle (sidechain) |
| **loudnorm** | le filtre FFmpeg de normalisation, passé deux fois |
| **xfade** | les transitions FFmpeg entre parties d'un assemblage (`smoothleft`, `zoomin`…) |
| **CFR** | cadence d'images constante, imposée à l'ingestion |
