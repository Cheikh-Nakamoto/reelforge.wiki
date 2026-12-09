Merci de vouloir aider. Un rapport de bug avec un rush court qui reproduit le problème, un nouveau style, une
meilleure heuristique ou le lexique d'une autre langue sont tous les bienvenus. La version de référence de ces
règles est [CONTRIBUTING.md](https://github.com/Cheikh-Nakamoto/reelforge/blob/main/CONTRIBUTING.md) (en
anglais) ; cette page la reprend en français et la complète.

## Préparer son poste

```bash
git clone https://github.com/Cheikh-Nakamoto/reelforge.git
cd reelforge
npm install            # dépendances + compilation de dist/
node dist/cli.js doctor
```

Tout le reste de l'installation est dans [Installation](Installation).

## Avant d'ouvrir une pull request

```bash
npm run typecheck      # tsc --noEmit, environ 1 s
npm test               # node:test, 218 tests, environ 12 s sur la machine de mesure
```

Mesuré le 2026-12-09 sur la machine de mesure (i5-7200U) : `npm run typecheck` 0,9 s ; `npm test` 11,5 s pour
218 tests. Un test lit les tickets de développement locaux de `.scratch/tickets/` (gitignorés) : s'il échoue sur
un de vos tickets locaux (ordre des champs d'en-tête), corrigez le ticket, pas le test.

`test/mcp.test.ts` lance `dist/mcp.js` : faites `npm run build` avant `npm test` si vous avez modifié `src/`.

Si vous avez touché `src/steps/html.ts`, `matte.ts`, `audio.ts` ou `render.ts`, rendez aussi un rush court et
**regardez** le résultat :

```bash
scripts/make-fixture.sh <video-avec-une-personne.mp4>   # fabrique rushs/test-synth.mp4 (voix Piper)
node dist/cli.js run rushs/test-synth.mp4 --style reel-dynamique --approve-cut
xdg-open work/test-synth/08-qa/sheet_9x16.png
npm run e2e -- rushs/test-synth.mp4                     # tout le pipeline par le serveur MCP, comme un agent
```

Regardez la planche contact dans `work/<projet>/08-qa/` et une image pleine résolution de chaque mot derrière
(recadrez sur la tête). Dites dans la PR ce que vous avez vérifié.

## Les règles du code

Lisez [CLAUDE.md](https://github.com/Cheikh-Nakamoto/reelforge/blob/main/CLAUDE.md) : il vaut aussi pour les
humains. En bref :

- chaque étape a une heuristique déterministe par défaut et écrit un fichier qu'un agent ou une personne peut
  modifier ; aucun appel de modèle pour une décision éditoriale (décision 2) ;
- la logique pure (`cutplan.ts`, `beats.ts`, `html.ts`) a des tests unitaires ; développez-la en TDD ;
- les étapes de montage (cut, compose, audio, render) se relancent quand leur code change ; augmentez à la main la
  `version` d'ingest, transcribe ou matte quand leur sortie change ;
- les commentaires disent pourquoi, pas quoi ;
- chaque nouvelle dépendance ou modèle doit permettre la redistribution non commerciale et entre dans
  [THIRD_PARTY.md](https://github.com/Cheikh-Nakamoto/reelforge/blob/main/THIRD_PARTY.md) : pas de code GPL lié
  dans le processus, pas de poids non commerciaux ou share-alike.

Où ajouter quoi (une clé de style, un graphique, un effet, un outil MCP, une langue) : voir
[Architecture](Architecture#où-ajouter-quoi).

## Les styles

Un style est un fichier YAML de `styles/`, validé par `src/lib/style.ts`. Lancez `npm run schema` après avoir
changé le schéma. Une PR de style contient une planche contact d'un rendu d'essai dans les deux formats. Voir
[Créer votre style](Styles-recettes-et-références#créer-votre-style).

## La documentation

- `docs/` est la source dans le dépôt (en français), versionnée avec le code ;
- ce wiki la reprend et la détaille (mesures, exemples réels, diagrammes) ;
- une commande citée dans la doc doit avoir été lancée et marcher ; un chiffre doit venir d'une mesure datée,
  sinon il est écrit « non mesuré ».

Le wiki est un dépôt git à part : `git clone https://github.com/Cheikh-Nakamoto/reelforge.wiki.git`, à cloner à
côté du dépôt, jamais dedans.

## La licence des contributions

reelforge est distribué sous [PolyForm Noncommercial 1.0.0](https://github.com/Cheikh-Nakamoto/reelforge/blob/main/LICENSE),
et son auteur propose aussi des licences commerciales
([COMMERCIAL.md](https://github.com/Cheikh-Nakamoto/reelforge/blob/main/COMMERCIAL.md)). Pour que cela reste
possible, en soumettant une contribution (code, doc, styles, médias), vous certifiez l'avoir écrite ou avoir le
droit de la soumettre, et vous acceptez :

1. qu'elle soit sous PolyForm Noncommercial 1.0.0 pour tout le monde, comme le reste du projet ;
2. d'accorder à l'auteur du projet, cheikh-nakamoto, une licence perpétuelle, mondiale, non exclusive, gratuite et
   irrévocable de l'utiliser, la modifier, la distribuer et la sous-licencier, y compris à des conditions
   commerciales.

Vous gardez le droit d'auteur. Signez vos commits pour enregistrer cet accord : `git commit -s` (ajoute
`Signed-off-by: Votre Nom <vous@example.com>`). Si vous ne pouvez pas accepter le point 2, ouvrez une issue avant
d'écrire du code. *Ce n'est pas un conseil juridique.*

## Signaler un problème

Ouvrez une [issue](https://github.com/Cheikh-Nakamoto/reelforge/issues) avec : la commande ou l'outil MCP lancé,
la sortie de `node dist/cli.js doctor`, le style, et si possible `work/<projet>/08-qa/qa.json`, la planche contact
et les dernières lignes de `events.jsonl`. N'y joignez pas d'images que vous n'avez pas le droit de partager.
