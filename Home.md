**reelforge** monte vos vidéos face caméra **sur votre machine**. Vous lui donnez un rush brut : il coupe les
silences, les hésitations et les prises ratées, ajoute des sous-titres animés, glisse des mots derrière vous, place
des animations au bon moment, mixe le son à −16 LUFS et exporte en 16:9 et 9:16. Un agent IA (Claude Code, Codex,
Cursor… tout client **MCP**) tient le rôle du monteur : il relit les propositions, les corrige, regarde le rendu.

> Le dépôt s'appelle **reelforge** ; la commande, le paquet et le serveur MCP s'appellent **studio**
> (`node dist/cli.js`, outils `studio_*`). C'est le même logiciel.

Ce wiki est la documentation détaillée. La documentation de référence versionnée avec le code est dans
[`docs/`](https://github.com/Cheikh-Nakamoto/reelforge/tree/main/docs) ; le wiki la reprend entièrement et la
complète : mesures datées (tokens, CPU, RAM, disque), exemples d'appels réels avec leurs sorties, diagrammes.

```
 votre rush ──▶ studio propose ──▶ l'agent relit et corrige ──▶ studio rend ──▶ l'agent vérifie ──▶ vidéo finale
                (plan de coupe,     (avec vous aux deux          (HyperFrames,    (planches contact,
                 motion design)      portes de revue)             FFmpeg)          loudness)
```

## Par où commencer ?

| Vous voulez… | Lisez |
|---|---|
| comprendre ce que fait reelforge et comment | [Découvrir reelforge](Découvrir) |
| l'installer, pas à pas, selon votre système | [Installation](Installation) |
| le brancher sur Claude Code, Codex, Cursor, VS Code… | [MCP → Brancher un client](MCP#brancher-un-client-mcp) |
| monter votre première vidéo | [Premier montage](Premier-montage) |
| savoir ce que ça coûte en tokens et en machine | [Tokens et coûts](Tokens-et-coûts) · [Performances](Performances-et-charge-machine) |

## Toutes les pages

**Utiliser**

- [Le pipeline](Pipeline) : les huit étapes, leurs entrées et sorties dans `work/`, ce que chacune coûte en tokens,
  en CPU et en temps, le cache.
- [Styles, recettes et références](Styles-recettes-et-références) : choisir un rendu, créer un style, garder un
  montage réussi, monter « comme » une vidéo que vous aimez ; toutes les clés de style.
- [Sous-titres](Sous-titres) : les quatre looks de studio, leurs réglages, et le skill `sous-titres-the-take`.
- [Multi-rushs et longs montages](Multi-rushs-et-longs-montages) : assembler plusieurs rushs, la bulle, les
  transitions ; découper un gros montage en tickets.
- [Tableau de bord](Tableau-de-bord) : suivre chaque étape, le rendu sur une timeline, le journal de l'agent.

**Référence**

- [MCP](MCP) : brancher chaque client, puis les 22 outils un par un (paramètres, retour, exemple réel, erreurs) et
  les prompts.
- [CLI](CLI) : chaque commande `studio`, avec ses options et des sorties réelles.
- [Fichiers d'un projet](Fichiers-du-projet) : l'arborescence `work/<projet>/`, `cutplan`, `beats.json`,
  `qa.json`, `receipt.json`.
- [Glossaire](Glossaire) : le vocabulaire.

**Mesures**

- [Tokens et coûts](Tokens-et-coûts) : tokens consommés par l'agent à chaque étape d'un vrai montage, coût par
  minute de vidéo, ce qui fait monter la facture, comment l'économiser.
- [Performances et charge machine](Performances-et-charge-machine) : temps, pic de RAM, CPU, disque et
  température par étape ; configuration minimale et conseillée ; les réglages qui allègent.

**Aller plus loin**

- [Architecture](Architecture) : la carte de `src/`, les diagrammes, le cache, le contrat HyperFrames, les
  décisions.
- [Contribuer](Contribuer) : tests, règles du code, licence des contributions.
- [Dépannage et FAQ](Dépannage-et-FAQ) : les erreurs fréquentes, classées par moment, et les questions de licence.

## Licence en une phrase

reelforge est sous **[PolyForm Noncommercial 1.0.0](https://github.com/Cheikh-Nakamoto/reelforge/blob/main/LICENSE)** :
libre pour un usage personnel, éducatif, associatif ou de recherche. Un usage commercial (un client, un employeur,
une chaîne monétisée) demande une licence de l'auteur, voir
[COMMERCIAL.md](https://github.com/Cheikh-Nakamoto/reelforge/blob/main/COMMERCIAL.md).
