## Assembler plusieurs rushs

> **Dans ce chapitre** : faire **une** vidéo à partir de plusieurs fichiers (une intro face caméra, un
> enregistrement d'écran, une explication), réduire le visage en bulle ou en carte, choisir les transitions, et
> l'ordre des opérations.

### Le principe

Chaque rush devient une **partie**, avec sa propre coupe, relue comme un projet seul. Les parties sont ensuite
ajustées à un même cadre, posées sur un fond flou, et jointes par des transitions. Le projet assemblé reprend
ensuite le pipeline normal (motion design, composition, son, rendu, QA) comme s'il s'agissait d'un seul rush.

```
 intro.mp4 ──▶ projet « intro »  ── coupe relue ──┐
 demo.mp4  ──▶ projet « demo »   ── coupe relue ──┼──▶ assemblage « mon-short » ──▶ beats ──▶ produce
 expli.mp4 ──▶ projet « expli »  ── coupe relue ──┘     (03-cut/ synthétique, assembly.json)
```

### La spécification

Un fichier YAML (CLI) ou un objet JSON (MCP) :

```yaml
name: mon-short            # le projet de sortie : minuscules, chiffres, tirets
style: tech-explainer
parts:
  - source: rushs/intro.mp4          # un rush : le projet est créé
  - source: rushs/demo.mp4
    kind: screen                     # enregistrement d'écran : pas de personne à détourer
  - project: expli                   # ou un projet existant
    reduce:
      mode: bubble                   # le visage en bulle dans un coin…
      broll: demo                    # …au-dessus de la démo (une partie ou un fichier)
      from: 8                        # à partir de la 8e seconde de la démo
transitions: [smoothleft]            # chaque jonction suit la même direction
```

| Champ | Sens | Défaut |
|---|---|---|
| `name` | nom du projet assemblé | obligatoire |
| `style` | style du montage final | obligatoire |
| `parts[].project` / `source` | un projet existant, ou un rush à partir duquel en créer un | l'un des deux |
| `parts[].name` | nom du projet créé depuis `source` | tiré du nom de fichier |
| `parts[].kind` | `face` ou `screen` | détecté au survol du détourage |
| `parts[].reduce.mode` | `bubble` (coin, au-dessus d'un B-roll) ou `card` (carte arrondie, place pour un graphique) | `bubble` |
| `parts[].reduce.broll` | ce qui passe en plein cadre derrière : une partie ou un fichier | le fond (`frame.stage`) |
| `parts[].reduce.from` | secondes de départ dans le B-roll | 0 |
| `parts[].reduce.start` / `end` | fenêtre de réduction dans la partie (timeline coupée) | toute la partie |
| `transitions` | transition à chaque jonction, dans l'ordre, répétées en boucle | `[smoothleft]` |
| `transitionDuration` | durée d'une transition, en secondes (0,1 à 1,5) | 0,45 |
| `overrides` | réglages de style du montage final | — |
| `like` | une vidéo de référence ([chapitre 6](Styles-recettes-et-références#les-références--monter-comme-une-vidéo-que-vous-aimez)) | — |

### Les transitions

Les transitions sont des `xfade` FFmpeg : `smoothleft`, `zoomin`, `slideup`, `circleopen`, `hblur`…, ou `cut` pour
une coupe franche.

Choisissez **un courant et deux ou trois sortes au plus**. Un film qui part à gauche, puis en haut, puis à droite
se lit comme une erreur :

- `smoothleft` pour une jonction ordinaire ;
- `zoomin` seulement quand la partie suivante va plus loin dans la même idée ;
- `cut` pour une rupture franche.

Les fondus (`fade`, `fadeblack`, `fadewhite`, `dissolve`) sont déconseillés : une jonction doit porter le mouvement
d'un côté à l'autre de la coupe.

### Le déroulé

#### Avec un agent

> J'ai trois rushs pour une démo : /home/vous/rushs/intro.mp4, demo.mp4 (l'écran) et expli.mp4. Pendant
> l'explication, mets mon visage en bulle au-dessus de la démo.

1. L'agent écrit la spécification et appelle `studio_assemble { spec }`.
2. Le job prépare chaque partie (ingestion, transcription, plan de coupe), puis **s'arrête** en listant les parties
   dont la coupe n'est pas relue.
3. L'agent relit et applique la coupe de **chaque partie** : `studio_cut_review` puis `studio_cut_apply`, avec
   `project` égal au nom de la partie.
4. Il rappelle `studio_assemble { spec }`. L'assemblage se construit.
5. Il continue sur le projet assemblé : `studio_beats`, puis `studio_produce`, puis `studio_qa`, avec
   `project: "mon-short"`.

La recette `demo-produit` décrit exactement cette structure.

#### En ligne de commande

```bash
node dist/cli.js assemble mon-short.yaml                # prépare les parties et s'arrête aux coupes
node dist/cli.js cut intro --apply                      # après relecture de work/intro/03-cut/cutplan.md
node dist/cli.js cut demo --apply
node dist/cli.js cut expli --apply
node dist/cli.js assemble mon-short.yaml                # construit l'assemblage et produit
```

`--approve-cut` approuve toutes les coupes sans relecture (pour un essai).

### Bon à savoir

- **L'ordre des parties suit le discours.** Si l'explication dit « comme je le montrais tout à l'heure », elle
  vient après la démo.
- **Une marque mal entendue se corrige dans la partie**, avec `studio_fix_words` sur le projet de la partie.
  L'assemblage reprend la correction quand il est reconstruit.
- **Pas de mots derrière** sur un enregistrement d'écran ni dans un cadre réduit : il n'y a pas de personne en
  plein cadre à faire passer devant.
- **Le téléphone 3D** : avec `frame.device: true`, les enregistrements d'écran flottent dans un téléphone en
  perspective CSS au lieu d'être posés à plat.
- **Vérifiez la bulle sur la planche contact.** Elle ne doit rien cacher d'important de l'écran.
- **Un assemblage est un long montage.** Pensez aux [tickets](Multi-rushs-et-longs-montages).



## Longs montages : les tickets

> **Dans ce chapitre** : pourquoi une seule session d'agent ne suffit pas pour un gros montage, comment studio le
> découpe en **tickets**, et les trois façons de les exécuter.

### Le problème

Chaque planche contact, chaque plan de coupe et chaque `beats.json` relu remplit le contexte de l'agent. Un
montage complet (relecture de la coupe, beats, rendu, QA, tours de correction, second format) dépasse environ
**140 000 tokens** sur une session. C'est arrivé sur un vrai projet. Au-delà, l'agent oublie le début, résume mal,
ou s'arrête.

### La solution : un ticket par session neuve

studio découpe le travail d'un projet en tickets, chacun calibré pour une session d'agent **au contexte neuf** et
porteur de tout son contexte. Le découpage par défaut, déterministe :

| Ticket | Contenu | Porte de revue |
|---|---|---|
| un par partie (assemblage) | revue du plan de coupe de la partie | oui |
| revue du plan de coupe | relire, corriger, appliquer | oui |
| motion design | proposer et relire les beats | — |
| rendu et QA du premier format | produire, regarder les planches | oui |
| rendu et QA de chaque autre format | idem | — |
| tours de correction | écrits après une QA qui laisse des avertissements | — |

Les tickets sont écrits à la création du projet (ou de l'assemblage) et réécrits après chaque QA, dans
`work/<projet>/tickets/` :

```
work/mon-projet/tickets/
  README.md          tableau des tickets (généré, ne pas éditer)
  plan.json
  0001-cut.md
  0002-beats.md
  0003-produce.md
  0004-format-16x9.md
```

Un ticket ressemble à ceci :

```markdown
---
id: 0002
statut: ouvert
dépend de: 0001
---

# Motion design : revue des beats

## Contexte
Projet `mon-projet`, style `reel-dynamique`. Formats : 9x16, 16x9.
Cette session ne connaît rien des précédentes : `skills/studio/SKILL.md` décrit les outils…

## Terminé quand
- [ ] `studio_beats { project: "mon-projet", action: "propose" }` a fini.
- [ ] Beats revus selon l'étape 5 : mots derrière rares, graphismes et effets justifiés…
- [ ] `studio_beats { action: "set", beats }` a accepté l'objet corrigé.
```

Un ticket marqué **checkpoint** est une porte de revue : il attend votre réponse.

### Quand passer aux tickets

- le montage est un **assemblage** ;
- il y a **plus d'un format** ;
- vous le demandez, ou l'agent sent que sa session s'allonge.

### Relire le découpage

Avant de lancer, l'agent (ou vous) peut ajuster le découpage :

- `studio_tickets { project, action: "show" }` : le tableau et le texte de chaque ticket ;
- `studio_tickets { project, action: "set", tickets: [...] }` : remplace tous les tickets ouverts. Vous pouvez
  fusionner deux tickets trop petits, ou ajouter un checkpoint là où vous voulez juger ;
- `studio_tickets { project, action: "propose" }` : revient au découpage par défaut, en gardant les tickets faits.

### Trois façons d'exécuter les tickets

#### 1. Une session pilote avec des sous-agents (recommandé)

Pour les clients qui lancent des sous-agents, comme Claude Code :

```
/mcp__studio__tickets mon-projet
```

La session devient **pilote**. Elle ne fait aucun ticket elle-même et ne lit ni planche ni plan de coupe. À chaque
tour :

1. `studio_ticket_next` donne le prochain ticket prêt (ouvert, dépendances faites) ;
2. un **sous-agent neuf** l'exécute (prompt `ticket`) et ne rend que trois lignes : livré, vérifié, reste ;
3. sur un checkpoint, un premier sous-agent prépare la question, le pilote **vous la pose** et attend, puis un
   second sous-agent applique votre réponse.

La session pilote ne grandit que de trois lignes par ticket. Un seul ticket tourne à la fois, car un rendu prend
tout le processeur.

#### 2. Le script sans tête : une session `claude -p` par ticket

Quand votre client ne lance pas de sous-agents, ou quand même les résumés du pilote deviendraient trop longs
(beaucoup de parties, beaucoup de tours), lancez depuis un terminal, dans le dossier studio :

```bash
scripts/ticket-loop.sh mon-projet
```

Chaque ticket part dans une session `claude -p` neuve. Une question de checkpoint s'affiche dans le terminal : une
réponse vide, ou Ctrl-D, arrête la boucle et laisse le ticket ouvert. La boucle s'arrête aussi sur un ticket resté
ouvert. Pour passer des options à chaque session :

```bash
TICKET_LOOP_CLAUDE_ARGS="--model sonnet" scripts/ticket-loop.sh mon-projet
```

Le script utilise la CLI Claude Code. Avec un autre client en ligne de commande, la même boucle s'écrit avec son
mode non interactif, par exemple `codex exec`, en lui passant le texte du prompt `ticket`.

#### 3. À la main, ticket par ticket

Dans n'importe quel client : videz le contexte (`/clear` ou une nouvelle conversation), puis demandez le prompt
`ticket` avec le nom du projet (Claude Code : `/mcp__studio__ticket mon-projet`). Recommencez pour chaque ticket.

### En ligne de commande

```bash
node dist/cli.js tickets mon-projet                       # le tableau
node dist/cli.js tickets mon-projet --next                # le prochain ticket, en entier
node dist/cli.js tickets mon-projet --close 0002 --result "Beats relus : 2 effets retirés, compteur corrigé."
node dist/cli.js tickets mon-projet --close 0003 --status ouvert --reprise "Rendu 9x16 fait, QA à relire."
node dist/cli.js tickets mon-projet --propose             # revenir au découpage par défaut
```

Chaque fermeture est journalisée et apparaît dans le [tableau de bord](Tableau-de-bord).

### Et si je fais `/clear` pendant qu'un ticket tourne ?

Un `/clear` vide la conversation affichée, mais il n'arrête pas forcément un calcul déjà lancé : un rendu en cours
peut continuer jusqu'au bout. Avant de relancer un ticket, regardez où en est le projet avec `studio_status`, ou
dans le tableau de bord, pour ne pas lancer deux calculs sur le même `work/<projet>/`.


