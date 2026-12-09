> **Dans ce chapitre** : ce que studio fait de votre rush, le rôle de l'agent, le vocabulaire utilisé partout dans
> la documentation, et les limites à connaître avant de commencer.

## Ce que studio fait de votre rush

Vous filmez une prise face caméra, au téléphone ou à la webcam, sans vous soucier des hésitations. studio
s'occupe du reste.

| Votre rush brut | Ce que studio en fait |
|---|---|
| des silences, des « euh », des « bah » | coupés, les pauses ramenées à une respiration |
| une phrase ratée puis reprise (« non attends, je recommence ») | la prise ratée retirée, la dernière bonne gardée |
| aucun texte à l'écran | des sous-titres courts (2–3 mots), lisibles, animés au rythme de la voix |
| un plan fixe | des zooms alternés sur les coupes, une lente poussée de caméra, des effets dosés |
| des chiffres, une URL, une question | un compteur qui défile, une barre d'adresse qui se tape, une carte question… |
| un mot important | posé en grand **derrière vous** : votre tête passe devant les lettres |
| un son de téléphone | débruité, compressé, normalisé à −16 LUFS, avec bruitages et musique en ducking |
| un format | deux exports, 16:9 (YouTube) et 9:16 (TikTok, Reels, Shorts) |

Tout tourne sur votre machine : FFmpeg pour l'image et le son, Parakeet et whisper.cpp pour la transcription,
U²-Net pour détourer la personne, et [HyperFrames](https://github.com/heygen-com/hyperframes) (HTML et GSAP
rendus par un Chrome sans interface) pour la composition. studio n'envoie rien hors de votre ordinateur, et la
télémétrie de chaque outil qu'il lance est coupée.

> **Ce que voit l'agent.** Pour relire, l'agent reçoit dans les réponses des outils la transcription, le plan de
> coupe, le plan de motion design et les planches contact (des vignettes de la vidéo). Si votre client utilise un
> modèle hébergé (Claude, GPT, Gemini…), ces éléments passent par son fournisseur, selon les conditions de votre
> client. Les fichiers vidéo et audio eux-mêmes restent sur votre machine. Pour que **rien** ne sorte, pilotez
> studio en ligne de commande, ou branchez-le sur un client qui fait tourner un modèle local.

## Qui fait quoi : studio et l'agent

studio ne contient **aucun modèle de langage**. Chaque décision a une heuristique par défaut, déterministe et
testée. Par exemple : « un mot répété en début de phrase est un bégaiement », « une phrase recommencée est une
prise ratée ». Chaque proposition est écrite dans un fichier lisible.

L'agent, le LLM de votre client MCP, joue le **monteur** :

```
           studio (local, déterministe)                     l'agent (votre client MCP)
 ┌───────────────────────────────────────────┐   ┌─────────────────────────────────────────┐
 │ ingère, transcrit, mesure les silences     │   │                                         │
 │ propose un plan de coupe (cutplan.md) ─────┼──▶│ relit : garde la bonne prise,           │
 │                                            │◀──┼─ retire un « Heu » mal entendu…         │
 │ applique la coupe, détoure la personne     │   │                                         │
 │ propose un motion design (beats.json) ─────┼──▶│ relit : mots derrière, graphiques,      │
 │                                            │◀──┼─ effets, emojis, fautes de transcription│
 │ compose, mixe, rend, fait la QA ───────────┼──▶│ regarde les planches contact,           │
 │                                            │◀──┼─ corrige, relance (3 tours au plus)     │
 └───────────────────────────────────────────┘   └─────────────────────────────────────────┘
```

Cette séparation a deux avantages. Le même rush donne toujours la même proposition, donc vous pouvez reproduire
et déboguer un montage. Et le choix éditorial reste lisible : vous pouvez ouvrir `cutplan.md` ou `beats.json` et
voir exactement ce qui sera coupé ou animé, et pourquoi.

## Deux portes de revue

Le montage s'arrête deux fois pour qu'un humain, ou l'agent avec vous, valide :

1. **Le plan de coupe.** Avant de couper quoi que ce soit, studio montre la transcription avec les mots retirés
   barrés. Rien n'est rendu tant que ce plan n'est pas approuvé.
2. **Les planches contact.** Après le rendu, studio produit une image par export, avec une vignette par seconde
   et l'horodatage, plus la mesure du volume. L'agent les regarde : sous-titres lisibles et hors du visage, mots
   derrière bien cachés par la tête, rien de coupé au bord du cadre.

Entre les deux, l'agent relit le **motion design**. Ce n'est pas une porte obligatoire, mais c'est là que se joue
la qualité du montage.

## Deux façons de piloter studio

| | Avec un agent (MCP) | En ligne de commande (CLI) |
|---|---|---|
| pour qui | tout le monde | scripts, automatisation, débogage |
| comment | vous demandez « monte rushs/ma-video.mp4 en style reel-dynamique » | `node dist/cli.js run rushs/ma-video.mp4 --style reel-dynamique` |
| relecture | l'agent relit et corrige, vous validez | vous lisez `cutplan.md` et vous corrigez avec `studio cut` |
| programme | `dist/mcp.js` (serveur MCP, transport stdio) | `dist/cli.js` |

Les deux appellent exactement les mêmes fonctions et écrivent dans le même dossier `work/`. Vous pouvez commencer
un projet par l'agent et le finir en ligne de commande, ou l'inverse.

## Le vocabulaire

Ces mots reviennent dans toute la documentation, dans les outils et dans les fichiers.

| Terme | Sens |
|---|---|
| **rush** | une vidéo source telle qu'elle sort de la caméra ou de l'enregistreur d'écran |
| **projet** | le travail sur un rush (ou un assemblage), rangé dans `work/<projet>/` ; son nom vient du nom du fichier |
| **étape** | un des huit stades du pipeline : ingest, transcribe, cut, matte, compose, audio, render, qa |
| **plan de coupe** | la liste des mots gardés et retirés, avec la raison de chaque coupe (`cutplan.md`) |
| **plan** (au sens montage) | un morceau continu de rush conservé entre deux coupes |
| **beats** | le plan de motion design (`beats.json`) : sous-titres, mots derrière, graphiques, effets, bruitages |
| **mot derrière** | un grand mot posé entre le fond et la personne détourée ; la tête passe devant |
| **matte** | le détourage de la personne (son masque alpha) |
| **style** | un fichier `styles/*.yaml` qui fixe polices, couleurs, rythme, sous-titres, effets, étalonnage, son |
| **overrides** | des réglages de style propres à un projet, posés par-dessus le style sans le modifier |
| **recette** | un montage validé gardé pour les suivants : brief pour l'agent, style, overrides, formats |
| **référence** | une vidéo que vous aimez, mesurée pour en reproduire l'énergie (`--like`) |
| **assemblage** | plusieurs rushs (parties) joints en une seule vidéo |
| **partie** | un rush à l'intérieur d'un assemblage, avec sa propre coupe relue |
| **porte de revue** | un point où le montage attend une validation humaine |
| **ticket** | une unité de travail calibrée pour une session d'agent neuve, pour les longs montages |
| **job** | un calcul lancé en arrière-plan par le serveur MCP ; l'agent le suit avec `studio_status` |

## Ce que studio ne fait pas (encore)

Mieux vaut le savoir avant de filmer :

- **Le détourage reconnaît les personnes, pas les objets.** Un téléphone ou un micro tenu en main est découpé hors
  du sujet, et le mot derrière passe devant lui. Une autre personne dans le champ est détourée aussi.
- **Mouvement rapide et fond chargé font scintiller le détourage.** studio retire alors le mot derrière plutôt que
  de livrer un scintillement, et le signale dans la QA.
- **Les lexiques sont en français.** La transcription fonctionne dans les autres langues que Parakeet couvre, mais
  la détection des hésitations, des reprises et des mots vides (`src/lib/words.ts`) est écrite pour le français.
- **Les marques et les URL sont souvent mal entendues.** On les corrige une fois pour toutes
  (`studio_fix_words`), voir [le pipeline](Pipeline#2-transcribe--la-transcription-mot-à-mot).
- **Pas de GPU requis, donc des rendus longs.** Comptez 12 à 20 minutes pour les deux formats d'un rush de 30 s sur
  un portable 4 cœurs. Le projet choisit la qualité plutôt que la vitesse : un effet n'est jamais simplifié pour
  gagner du temps de calcul.
- **Linux et macOS uniquement.** Sous Windows, passez par WSL2, voir [Installer](Installation#windows-wsl2).



## Le temps réel d'un montage

Les durées ci-dessus viennent de mesures antérieures, sur des styles plus légers. Mesure du 2026-12-09 sur le même
type de portable (Core i5-7200U, 4 threads, sans carte graphique dédiée), avec le style le plus chargé
(`reel-dynamique`, mots derrière, scène plein écran, effets) : **34 minutes** de machine pour un rush de 30 s en
deux formats, dont 12 min 38 de composition et 10 min 37 de rendu. Le détail est sur
[Performances et charge machine](Performances-et-charge-machine).

## Pourquoi reelforge

Monter une vidéo face caméra, c'est surtout du travail mécanique autour de quelques choix de monteur : quelle prise
garder, quel mot mérite d'être grand, où un chiffre doit défiler. reelforge fait la partie mécanique avec des modèles
locaux spécialisés et des règles simples, et expose chaque choix dans un fichier lisible et modifiable. L'agent qui le
pilote par MCP joue le monteur : il lit le plan de coupe et le plan de motion design, les corrige, lance le rendu,
puis **regarde le résultat** (les planches contact) et corrige ce qui ne va pas.

Pas d'API payante dans le pipeline, pas de nuage, pas de télémétrie, pas de modèle de langage à l'intérieur du
pipeline : seuls les tokens de l'agent sont payants ([Tokens et coûts](Tokens-et-coûts)).

## Les fonctionnalités en détail

Reprises du README d'origine du dépôt, en français.

- **Un plan de coupe lisible.** Les hésitations (« euh », « bah »), les bégaiements et les prises ratées (une phrase
  reprise, ou annoncée par « je recommence ») sont barrés dans `cutplan.md` ; les longues pauses sont ramenées à une
  respiration. Les points de coupe se calent sur les silences mesurés : une dérive de minutage de la transcription ne
  mange jamais une syllabe.
- **Des scènes punchline.** Les phrases courtes les plus fortes passent en typographie cinétique plein écran : chaque
  mot tombe au moment où il est dit, avec flou de mouvement et secousse à l'atterrissage ; le mot clé prend une face
  3D extrudée.
- **Les captures d'écran dans un téléphone 3D flottant**, avec des transitions entre les parties assemblées (zoom,
  iris, flou) et une lente poussée de caméra sur chaque prise. Tout se rend sur le CPU : plus le style est chargé,
  plus le rendu est long.
- **Un motion design qui dépend de ce qui est dit.** Un nombre prononcé défile en compteur, une URL se tape dans une
  barre d'adresse, « X au lieu de Y » devient une carte A contre B, « c'est-à-dire » une définition, une question une
  carte question, un « abonnez-vous » final un bouton d'appel à l'action, et la phrase d'ouverture un titre 3D.
- **Des sous-titres de format court.** Deux ou trois mots à la fois, grands et gras, lisibles sans boîte (contour et
  ombre dure), jamais terminés sur un article ; le mot prononcé est marqué et le mot clé grossi sur sa propre ligne.
  Quatre looks : `bold` (le mot prononcé passe en couleur d'accent et saute), `pill` (il saute sur une pastille),
  `editorial` (mot clé en italique serif) et `minimal` (blanc, sans couleur). Un emoji en rapport (💰 ⏱️ 🌐 🎉…)
  apparaît au-dessus comme un autocollant quand un mot l'appelle. Les graphiques entrent avec une perspective 3D CSS.
  Voir aussi [Sous-titres](Sous-titres).
- **Des mots derrière la personne.** Un à trois mots forts (prononcés fort, tenus, en fin de proposition, chiffres)
  glissent entre le décor et la personne. La personne n'est détourée qu'autour de ces mots, chaque fenêtre est
  vérifiée contre le scintillement, et une fenêtre instable est remplacée, jamais livrée.
- **Monter comme une référence.** `studio reference clip.mp4` (ou `studio_reference`) mesure sur votre machine un
  reel que vous aimez : coupes par seconde, flashs blancs, stroboscopes, zooms de frappe, échelles de jump-zoom,
  secousses, whip pans, luminosité, saturation, letterbox. Il en tire des réglages de style ; `--like clip.mp4` sur
  `run` ou `assemble` les applique, `--save-recipe` en fait une recette, et la QA compare l'énergie du rendu à celle
  de la référence. Du calcul de pixels sur des images grises de 96 px, sans modèle, rien n'est envoyé.
- **Des sous-titres animés** groupés sur les pauses, les virgules et les fins de proposition : le groupe apparaît
  d'un coup, ou chaque mot tombe quand il est dit (slam, rise), ou s'allume façon karaoké.
- **Des graphiques au bon moment** : compteurs pour les nombres prononcés (« 50 € par mois »), callouts,
  soulignements, badges et étapes de liste, déclenchés par un lexique propre à chaque style.
- **La caméra** : cadrage alterné sur les jump cuts, zoom sur l'emphase, étalonnage, grain, vignettage, letterbox.
- **Des effets façon CapCut, rationnés** par un budget par tranche de 10 s, jamais deux sur la même couche à la
  fois : zoom punch, secousse, whip pan, flash blanc, stroboscope, échelle de zooms, fuite de lumière, colour pop (le
  décor passe en noir et blanc, la personne reste en couleur, sous les mots derrière), et un RGB split et un glitch
  en tranches cuits dans l'image par FFmpeg, seulement dans leurs fenêtres (sans filtre navigateur, sans coût au
  rendu). Chaque style dit quels effets il autorise et combien par 10 s.
- **Des bruitages placés à l'oreille** : chaque fichier de la bibliothèque est mesuré une fois (attaque, crête,
  niveau) ; un bruitage tombe sur son attaque, ou un whoosh sur sa crête, et tous les fichiers d'un même type jouent
  au niveau de ce type.
- **Plusieurs rushs, une vidéo** : une intro, une capture d'écran commentée et une explication sont coupées
  séparément puis jointes ; la personne peut rétrécir en bulle dans un coin par-dessus la capture, ou dans une
  carte qui laisse la place à un compteur ou une liste. Voir [Multi-rushs et longs montages](Multi-rushs-et-longs-montages).
- **Solide sur un vrai son de téléphone** : les pauses sont mesurées par rapport au bruit de fond de chaque rush, et
  la transcription prend les mots de whisper avec le minutage de Parakeet.
- **Le son** : débruitage FFT, compression, loudnorm en deux passes à −16 LUFS, musique de fond avec ducking par
  sidechain, bruitages whoosh, pop et hit synthétisés.
- **Les deux formats** : un rush vertical devient un 16:9 sur un fond flouté ; un rush paysage est recadré en 9:16
  autour de la personne.
- **La QA** : une planche contact par export (une image par seconde, horodatée), loudness et crête vraie,
  `lint` et `check` de HyperFrames, et un `receipt.json` qui note chaque version, modèle et paramètre utilisés.

## Les trois styles livrés

| Style | Allure |
|---|---|
| `cinematic` | rythme posé, sous-titres éditoriaux qui montent mot à mot (mot clé en italique serif), un mot espacé derrière la personne, étalonnage contrasté, grain, letterbox 2.39 en 16:9 |
| `tech-explainer` | sous-titres en pastille (le mot prononcé sur une pastille d'accent), panneaux et compteurs en monospace, callouts sur les étapes, pièges et idées clés, image propre, léger zoom aux coupes |
| `reel-dynamique` | coupes serrées, zoom alterné à chaque coupe, sous-titres gras de deux mots en majuscules au centre, jusqu'à trois mots géants derrière la personne, bruitages marqués |

Copiez-en un pour faire le vôtre : chaque clé est décrite dans [Styles, recettes et références](Styles-recettes-et-références).

## D'où vient reelforge

reelforge s'appuie sur [HyperFrames](https://github.com/heygen-com/hyperframes) et a appris de
[ghost-editor](https://github.com/kurbaitaev/ghost-editor) et de [Kinocut / mcp-video](https://github.com/KyaniteLabs/kinocut).
Les logiciels et modèles tiers gardent leurs licences :
[THIRD_PARTY.md](https://github.com/Cheikh-Nakamoto/reelforge/blob/main/THIRD_PARTY.md).
