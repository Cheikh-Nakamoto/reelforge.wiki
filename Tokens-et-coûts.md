# Tokens et coûts

Ce que coûte un montage quand un agent (Claude Code) pilote reelforge par le MCP, **mesuré** sur un montage réel
le 2026-12-09, et ce qui fait monter ou baisser la facture.

> **À retenir.** Seul l'agent consomme des tokens. Tout le travail lourd (whisper, Parakeet, ffmpeg, détourage,
> rendu Chrome) tourne en local et coûte **0 token**. Le montage mesuré : rush face caméra de 29,6 s, vidéo finale
> de 16,8 s livrée en 16:9 et en 9:16, **3,33 $** au prix public de Claude Opus 5.5, dont environ un tiers pour
> deux tours de corrections après la QA. Un montage sans détour coûterait **environ 2 $** (estimation, voir plus
> bas). Sans agent, la CLI `studio` fait le même montage pour 0 token.

## Qui consomme quoi

| Travail | Où il tourne | Tokens |
|---|---|---|
| Questionnaire, choix de recette, relecture du plan de coupe, relecture des beats, lecture de la QA, décisions | Agent (Claude) | **oui** : chaque tour relit tout le contexte |
| Ingest, transcription (whisper.cpp + Parakeet), plan de coupe, coupe | Local (CPU) | 0 |
| Détourage U²-Net, proposition de beats, composition HyperFrames | Local (CPU) | 0 |
| Mixage audio, rendu Chrome headless, encodage, planches de QA | Local (CPU/GPU) | 0 |
| Tableau de bord | Local (navigateur) | 0 |

L'agent ne « voit » la vidéo que par ce que les outils lui renvoient : du texte (plan de coupe, beats, statut) et les
images des planches de QA. Les médias eux-mêmes ne passent jamais par le modèle.

## La mesure

**Montage** : `rushs/mesure-mcp.mp4`, un rush face caméra de 29,6 s en 1080p, une prise ratée et une reprise
annoncée. Coupé à 16,8 s, recette `reel-viral` (style `reel-dynamique`), deux formats.

**Commande** (session sans tête, tout l'échange est enregistré en JSON ligne) :

```bash
cd ~/reelforge
claude -p "Monte $HOME/reelforge/rushs/mesure-mcp.mp4. Je ne sais pas quel style choisir : passe par le questionnaire studio. Mes réponses : type « Reel viral », plateforme « Les deux », ton « Énergique », sous-titres « Gras qui claque », rythme « Serré », matière « Face caméra », extras « Mots derrière moi »." \
  --output-format stream-json --verbose \
  --mcp-config .mcp.json --strict-mcp-config \
  --permission-mode auto --permission-prompts none --allowedTools "mcp__studio__*" \
  --max-budget-usd 25 \
  --append-system-prompt "Tu tournes sans tête (claude -p) : personne ne lit tes questions pendant la session. Aux portes de revue (plan de coupe, planches de QA), décide toi-même comme un monteur exigeant, sans attendre de réponse, et va jusqu'à la livraison des deux formats." \
  > mcp-run.jsonl
```

`--allowedTools "mcp__studio__*"` n'a pas empêché l'agent d'utiliser aussi le shell et l'éditeur de Claude Code :
en mode `auto`, ces outils restent permis. L'agent a choisi lui-même la qualité `high` pour ses rendus. La
session a duré 1 h 34 (dont trois rendus ; d'autres travaux tournaient en même temps sur la machine, ce temps n'est
donc pas une mesure de performance).

**Comment on compte** : chaque message de l'assistant porte son `usage` (`input_tokens`,
`cache_creation_input_tokens`, `cache_read_input_tokens`, `output_tokens`). On attribue chaque message à une étape
du pipeline selon l'outil qu'il appelle, et l'événement final `result` donne le total (`total_cost_usd`,
`modelUsage`). Extrait du script de dépouillement :

```python
import json
for line in open("mcp-run.jsonl"):
    ev = json.loads(line)
    if ev.get("type") == "assistant":
        u = ev["message"]["usage"]
        tools = [c["name"] for c in ev["message"]["content"] if c.get("type") == "tool_use"]
        print(tools, u["cache_creation_input_tokens"], u["cache_read_input_tokens"])
    elif ev.get("type") == "result":
        print("total", ev["total_cost_usd"], ev["modelUsage"])
```

Machine : Claude Code avec Claude Opus 5.5 (modèle par défaut), 49 outils chargés (22 outils `studio_*` et les
outils de Claude Code). Prix publics utilisés pour le calcul : entrée 4 $/M tokens, sortie 20 $/M, écriture en
cache (1 h) 8 $/M, lecture du cache 0,20 $/M. Recalculé avec ces prix, le total retombe exactement sur le
`total_cost_usd` rapporté par Claude Code (3,329 $). Avec un abonnement Claude, ces tokens sont décomptés du quota
au lieu d'être facturés ; le volume reste le même.

## Résultat global

| | Valeur mesurée |
|---|---|
| Tours de l'agent | 71 (64 puis 7 après une notification de fin de tâche) |
| Appels d'outils | 67 (dont 24 outils `studio_*`) |
| Contexte au premier appel | 46 227 tokens (instructions, outils, skill `studio`) |
| Contexte au dernier appel | 158 757 tokens |
| Tokens lus en cache | 6 775 575 |
| Tokens écrits en cache | 158 755 |
| Tokens d'entrée hors cache | 134 |
| Tokens de sortie | 35 183 (dont 11 055 de réflexion) |
| Coût total (Opus 5.5, prix public) | **3,33 $** |
| Modèle auxiliaire (Haiku 5.5, tâches internes de Claude Code) | 0,0003 $ |
| Vidéo finale | 16,8 s, deux formats |
| **Coût par minute de vidéo finale** | **≈ 11,9 $** (mesuré, avec deux tours de corrections) |

Où part l'argent :

| Poste | Tokens | Coût | Part |
|---|---|---|---|
| Lecture du cache (le contexte relu à chaque tour) | 6,78 M | 1,36 $ | 41 % |
| Écriture en cache (ce qui s'ajoute au contexte) | 0,16 M | 1,27 $ | 38 % |
| Sortie (réponses, appels d'outils, réflexion) | 0,035 M | 0,70 $ | 21 % |
| Entrée hors cache | 134 | ≈ 0 $ | 0 % |

Le cache fait l'essentiel des économies : sans lui, les 6,9 M tokens d'entrée coûteraient environ 27 $ au lieu
de 2,6 $.

## Par étape du pipeline

Coût côté entrée (lecture et écriture du cache) attribué à l'étape en cours. Les tokens de sortie ne sont pas
répartis par étape : dans le flux `stream-json`, l'usage d'un message est relevé avant la fin de la génération,
donc seul le total de sortie (0,70 $) est fiable.

| Étape | Appels | Écrit en cache | Lu en cache | Coût entrée | Outils appelés |
|---|---|---|---|---|---|
| 0. Démarrage (skill, chargement des outils) | 2 | 55 116 | 46 225 | 0,45 $ | `Skill`, `ToolSearch` |
| 1. Questionnaire et recette | 2 | 6 271 | 113 884 | 0,07 $ | `studio_questionnaire`, `studio_dashboard`, `studio_recipe_preview` |
| 2. Création (ingest, transcription, plan) | 3 | 2 574 | 186 497 | 0,06 $ | `studio_create_project`, `studio_status`, attente |
| 3. Revue du plan de coupe | 24 | 29 732 | 1 901 205 | 0,62 $ | `studio_cut_review`, 23 commandes shell, 1 édition |
| 4. Application de la coupe | — | — | — | — | faite en CLI dans l'étape 3 |
| 5. Beats (proposition, relecture, correction) | 8 | 18 799 | 805 725 | 0,31 $ | `studio_beats` ×4, `studio_status` |
| 6. Produce (compose, audio, rendu) ×3 | 14 | 16 798 | 1 877 200 | 0,51 $ | `studio_produce` ×3, attentes |
| 7. QA et corrections | 14 | 29 465 | 1 844 839 | 0,61 $ | `studio_qa` ×2, lecture d'images, shell |
| Sortie (toutes étapes) | | | | 0,70 $ | |
| **Total** | **67** | **158 755** | **6 775 575** | **3,33 $** | |

Taille de ce que les outils renvoient à l'agent (chaque caractère entre dans le contexte et y reste) :

| Outil | Appels | Caractères renvoyés | Remarque |
|---|---|---|---|
| `studio_questionnaire` | 1 | 7 019 | les questions et leurs options |
| `studio_recipe_preview` | 1 | 1 286 | |
| `studio_create_project` | 1 | 1 034 | |
| `studio_status` | 4 | 8 456 (max 6 093) | le plus gros quand il liste les fichiers d'un projet avancé |
| `studio_cut_review` (avec `words: true`) | 1 | 2 022 | grandit avec la durée du rush |
| `studio_beats` | 4 | 15 282 (max 13 502) | `show` renvoie tout le `beats.json` : grandit avec la durée |
| `studio_produce` | 3 | 243 | lance un job, répond tout de suite |
| `studio_qa` | 2 | 2 490 + 5 images | les planches contact |
| Commandes shell de l'agent | 44 | 57 613 | lecture de code, mesures audio, attentes |

### Ce qui s'est passé dans ce montage (et pourquoi il a coûté plus que nécessaire)

Le montage mesuré n'est pas idéal, et c'est instructif :

- **Étape 3, détour par le code (≈ 0,45 $).** Le plan de coupe laissait 1 s de silence autour d'un petit bruit
  entre deux pauses. Au lieu de corriger le plan avec `studio_fix_words` ou `studio_cut_review`, l'agent a ouvert le
  code de `src/steps/cutplan.ts`, écrit un test, modifié la règle, recompilé et réappliqué la coupe en CLI. Cette
  modification a été retirée du dépôt après la mesure : elle n'avait pas été demandée.
- **Trois rendus au lieu d'un (≈ 0,75 $).** Après la première QA, l'agent a déplacé les sous-titres et ajouté un
  compteur, puis après la deuxième il a désactivé l'empilement des légendes. Chaque tour relance compose, audio,
  rendu et QA, et chaque attente relit tout le contexte.
- **Attentes en boucle.** Dix commandes shell d'attente (`sleep` jusqu'à l'apparition d'un fichier) : chaque
  réveil relit environ 150 000 tokens, soit environ 0,03 $ par réveil.
- En mode sans tête (`claude -p`), la session s'est terminée pendant le troisième rendu : personne n'a regardé la
  dernière QA.

**Estimation d'un montage sans détour** (non mesurée, calculée à partir des lignes ci-dessus) : démarrage 0,45 $,
questionnaire et création 0,13 $, revue et application de la coupe environ 0,15 $, beats 0,31 $, un seul tour
produce et QA environ 0,40 $, sortie environ 0,45 $ : **environ 1,9 $**, soit **environ 7 $ par minute** de vidéo
finale pour un court de 17 s.

## Ce qui fait monter la facture

| Facteur | Effet | Pourquoi |
|---|---|---|
| **Nombre de tours** | le premier facteur | chaque tour relit tout le contexte (0,20 $/M) ; à 150 000 tokens de contexte, un tour coûte environ 0,03 $ avant même de produire quoi que ce soit |
| **Relances (QA → corrections → rendu)** | +0,35 $ environ par tour complet (mesuré) | compose, audio, rendu et QA sont refaits, l'agent attend et relit les planches |
| **Rushs longs** | contexte plus gros | `studio_cut_review` (avec les mots) et `studio_beats show` renvoient un texte proportionnel à la durée : 13 500 caractères pour 17 s de beats, donc de l'ordre de 45 000 pour une minute (estimation linéaire, non mesurée) |
| **Longs montages en tickets** | une session par ticket | chaque ticket repart d'un contexte neuf (environ 46 000 tokens et 0,45 $ de démarrage, mesurés ici) : c'est voulu, cela évite qu'un contexte de 500 000 tokens soit relu à chaque tour |
| **Références vidéo** (`studio_reference`) | images en plus | l'analyse se fait en local, mais l'agent lit les images de la planche (non mesuré) |
| **Images de QA** | 5 images par passage | les planches contact sont envoyées au modèle |
| **Lecture de code par l'agent** | +0,45 $ dans ce montage | l'agent a lu et modifié `src/` au lieu de corriger le plan avec les outils prévus |

## Comment l'économiser

1. **Donner les réponses du questionnaire dans la première demande** (comme dans la commande ci-dessus) : pas
   d'aller-retour pour les questions.
2. **Corriger avec les outils prévus.** Un mot mal transcrit : `studio_fix_words`. Une coupe : `studio_cut_review`
   puis `studio_cut_apply`. Un beat : `studio_beats` avec `set`. Pas de lecture de `src/` pendant un montage.
   Pour le cadrer, ajouter à la demande : « Ne modifie pas le code de reelforge. »
3. **Valider avant de rendre.** Relire les beats (`studio_beats show`) une fois, sérieusement, avant `studio_produce` :
   un rendu de moins économise environ 0,35 $ et 10 minutes de machine.
4. **Rendre un seul format pendant les essais** (`formats: ["9x16"]`), les deux seulement à la fin : moins
   d'attente, donc moins de tours. La qualité `draft` n'accélère pas le rendu sur la machine de mesure ; l'agent
   avait choisi `high` à chaque rendu.
5. **Attendre avec `studio_status`** plutôt qu'avec des boucles `sleep` : un appel tous les quelques minutes suffit,
   et le tableau de bord montre l'avancement sans aucun token.
6. **Longs montages : passer aux tickets** ([Multi-rushs et longs montages](Multi-rushs-et-longs-montages)) et
   commencer une nouvelle session par ticket.
7. **Le travail mécanique en CLI.** Ingest, transcription, coupe et rendu se lancent aussi à la main
   (`node dist/cli.js run …`, voir [CLI](CLI)) pour 0 token ; l'agent ne sert alors qu'aux décisions.

## Ce qui n'a pas été mesuré

- Un montage multi-rushs ou un long montage en tickets : les chiffres ci-dessus sont ceux d'un court en un rush.
- L'effet d'un modèle plus petit (Sonnet, Haiku) sur le coût et sur la qualité des décisions.
- Le coût d'une référence vidéo (`studio_reference`).
- Les clients MCP autres que Claude Code.

Les fichiers bruts de la mesure (flux JSON, script de dépouillement) ne sont pas versionnés.

Voir aussi : [Performances et charge machine](Performances-et-charge-machine) pour le temps, le CPU et la RAM
de chaque étape.
