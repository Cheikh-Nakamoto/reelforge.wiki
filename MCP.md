## Brancher un client MCP

> **Dans ce chapitre** : comment un client lance studio, les trois réglages qui comptent, la configuration exacte
> pour chaque client courant, l'installation du **skill** qui apprend à l'agent à monter, et comment vérifier que
> tout est branché.

studio fonctionne avec **n'importe quel client qui accepte un serveur MCP local en stdio**. Ce chapitre donne la
configuration prête à copier pour Claude Code, Claude Desktop, Codex, Antigravity, Gemini CLI, Cursor, VS Code
(Copilot), Windsurf, Zed, Cline, OpenCode, ainsi qu'une recette générique pour les autres.

> Les formats de configuration ont été vérifiés le **25 octobre 2026**. Les clients évoluent vite : en cas de
> doute, la documentation officielle de votre client, liée dans chaque section, fait foi.

### Comment ça marche

```
 votre client (Claude Code, Codex, Antigravity…)
        │  lance, une fois par session :  node /chemin/absolu/vers/studio/dist/mcp.js
        ▼
 serveur studio ── stdin/stdout : messages MCP (appels d'outils, réponses, images)
        │          stderr : journaux
        ├── jobs en arrière-plan : transcription, détourage, rendu… (FFmpeg, HyperFrames, Chrome)
        └── écrit dans  <studio>/work/<projet>/
```

Le client démarre lui-même le serveur : vous n'avez rien à lancer à la main, et rien n'écoute sur le réseau. Le
serveur expose **22 outils** (`studio_*`) et des **prompts** : un par recette, plus `questionnaire`, `ticket` et
`tickets`. La liste complète est dans [la référence MCP](MCP).

### Les trois réglages qui comptent

#### 1. Un chemin absolu vers `dist/mcp.js`

Certains clients lancent le serveur depuis le dossier ouvert, d'autres depuis votre dossier personnel. Un chemin
relatif ne marche donc que par chance. Écrivez toujours le chemin complet, par exemple
`/home/vous/studio/dist/mcp.js`. Pour l'obtenir :

```bash
cd studio && echo "$(pwd)/dist/mcp.js"
```

Le nom du serveur, **`studio`**, compte aussi : les prompts s'appellent `mcp__studio__<nom>` dans Claude Code, et
le skill parle des outils `studio_*`.

#### 2. Des chemins absolus vers les rushs

Le serveur résout un chemin de rush depuis **son propre dossier de travail**, que vous ne contrôlez pas toujours.
Donnez à l'agent des chemins complets (« monte /home/vous/videos/rush.mp4 »), ou rangez vos rushs dans
`<studio>/rushs/` et ouvrez le client dans le dossier studio. Les projets, eux, vont toujours dans
`<studio>/work/`, quel que soit le dossier de lancement.

#### 3. Un délai d'outil d'au moins 10 minutes

Les calculs longs (transcription, détourage, rendu) tournent en **jobs d'arrière-plan** : l'outil répond tout de
suite et l'agent suit la progression avec `studio_status`. Quelques outils travaillent pourtant pendant l'appel.
`studio_cut_apply`, par exemple, rend la vidéo coupée : environ 50 s pour un rush de 30 s, davantage sur un long
rush. Un client qui coupe les outils au bout de 60 s fait échouer ces appels. Réglez le délai à **600 s** quand
votre client le permet ; chaque section indique où.

### Choisir sa configuration

| Client | Fichier ou commande | Portée | Skill |
|---|---|---|---|
| [Claude Code](#claude-code) | `.mcp.json` livré, ou `claude mcp add` | projet / utilisateur | natif (`.claude/skills/`) |
| [Claude Desktop](#claude-desktop) | `claude_desktop_config.json` | utilisateur | instructions de projet |
| [Codex](#codex-cli-ide-app) | `~/.codex/config.toml`, ou `codex mcp add` | utilisateur / projet | natif (`.agents/skills/`) |
| [Antigravity](#antigravity) | `~/.gemini/config/mcp_config.json` | utilisateur / projet | natif (`.agents/skills/`) |
| [Gemini CLI](#gemini-cli) | `~/.gemini/settings.json`, ou `gemini mcp add` | utilisateur / projet | `GEMINI.md` |
| [Cursor](#cursor) | `~/.cursor/mcp.json` | utilisateur / projet | règle |
| [VS Code (Copilot)](#vs-code-github-copilot) | `.vscode/mcp.json` | projet / utilisateur | instructions |
| [Windsurf](#windsurf) | `~/.codeium/windsurf/mcp_config.json` | utilisateur | règle |
| [Zed](#zed) | `settings.json` → `context_servers` | utilisateur | règle |
| [Cline / Roo Code](#cline-et-roo-code) | `cline_mcp_settings.json` | utilisateur | règle |
| [OpenCode](#opencode) | `opencode.json` | utilisateur / projet | `AGENTS.md` |
| [Autre client](#nimporte-quel-autre-client) | selon le client | — | instructions |

Dans tous les exemples, remplacez `/chemin/absolu/vers/studio` par le vôtre.

---

### Claude Code

Doc officielle : [Claude Code, MCP](https://docs.anthropic.com/en/docs/claude-code/mcp).

#### Dans le dossier studio (rien à configurer)

Le dépôt livre un `.mcp.json` et le lien `.claude/skills/studio`. Lancez Claude Code **depuis le dossier studio** :

```bash
cd /chemin/absolu/vers/studio
claude
```

Au premier lancement, Claude Code demande d'approuver le serveur `studio` déclaré par le projet : acceptez. Le
skill `studio` est chargé automatiquement, et les prompts apparaissent sous `/mcp__studio__…`.

#### Depuis n'importe quel dossier

Ajoutez le serveur pour votre utilisateur :

```bash
claude mcp add --scope user studio -- node /chemin/absolu/vers/studio/dist/mcp.js
```

Puis rendez le skill disponible partout :

```bash
mkdir -p ~/.claude/skills
ln -s /chemin/absolu/vers/studio/skills/studio ~/.claude/skills/studio
```

Pour passer une variable d'environnement, par exemple un dossier de projets ailleurs :

```bash
claude mcp add --scope user studio -e STUDIO_WORK_DIR=/data/studio-work -- node /chemin/absolu/vers/studio/dist/mcp.js
```

**Délai** : celui de Claude Code est très long par défaut ; rien à régler.
**Vérifier** : `claude mcp list` doit montrer `studio … ✔ Connected`. Dans une session, `/mcp` liste les outils.

---

### Claude Desktop

Doc officielle : [Connecter des serveurs MCP locaux](https://modelcontextprotocol.io/quickstart/user).

Ouvrez **Réglages → Développeur → Modifier la configuration**. Le fichier se trouve ici :

- macOS : `~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows : `%APPDATA%\Claude\claude_desktop_config.json` (avec studio dans WSL2, voir
  [plus bas](#windows-et-wsl2))

```json
{
  "mcpServers": {
    "studio": {
      "command": "node",
      "args": ["/chemin/absolu/vers/studio/dist/mcp.js"]
    }
  }
}
```

Redémarrez Claude Desktop. Si `node` n'est pas trouvé (cas fréquent avec nvm, que l'application ne voit pas),
mettez le chemin complet du binaire : `"command": "/home/vous/.nvm/versions/node/v22.12.0/bin/node"`. La commande
`which node` vous le donne.

**Skill** : si votre version gère les Skills (Réglages → Capacités), importez le dossier `skills/studio` en zip.
Sinon, créez un Projet et collez le contenu de `skills/studio/SKILL.md` dans ses instructions.
**Délai** : Claude Desktop impose son propre délai d'outil, non réglable. Si `studio_cut_apply` échoue sur un long
rush, lancez `node dist/cli.js cut <projet> --apply` dans un terminal, puis reprenez dans Claude Desktop.

---

### Codex (CLI, IDE, app)

Doc officielle : [Codex, MCP](https://learn.chatgpt.com/docs/extend/mcp?surface=cli) ·
[Codex, skills](https://learn.chatgpt.com/docs/build-skills).

En une commande :

```bash
codex mcp add studio -- node /chemin/absolu/vers/studio/dist/mcp.js
```

Ajoutez ensuite le délai dans `~/.codex/config.toml`, car celui de Codex est de 60 s par défaut. Vous pouvez aussi
écrire le bloc entier à la main :

```toml
[mcp_servers.studio]
command = "node"
args = ["/chemin/absolu/vers/studio/dist/mcp.js"]
startup_timeout_sec = 30
tool_timeout_sec = 600

# facultatif
# [mcp_servers.studio.env]
# STUDIO_WORK_DIR = "/data/studio-work"
```

Le même bloc peut aller dans `.codex/config.toml` à la racine d'un projet que vous avez marqué comme « de
confiance ».

**Skill** : Codex lit les skills dans `.agents/skills/` (dossier courant et racine du dépôt) et dans
`~/.agents/skills/` pour l'utilisateur :

```bash
mkdir -p ~/.agents/skills
ln -s /chemin/absolu/vers/studio/skills/studio ~/.agents/skills/studio
```

**Vérifier** : `codex mcp list`, puis `/mcp` dans une session.

---

### Antigravity

Doc officielle : [Antigravity, MCP](https://antigravity.google/docs/mcp) ·
[Antigravity, skills](https://antigravity.google/docs/skills/).

Dans l'éditeur : panneau de l'agent → menu **…** → **MCP Servers** → **Manage MCP Servers** → **View raw config**.
Le fichier global est `~/.gemini/config/mcp_config.json`. Pour un seul espace de travail, utilisez
`<espace>/.agents/mcp_config.json`.

```json
{
  "mcpServers": {
    "studio": {
      "command": "node",
      "args": ["/chemin/absolu/vers/studio/dist/mcp.js"],
      "timeoutSeconds": 600
    }
  }
}
```

`timeoutSeconds` remplace les deux délais par défaut : 180 s par appel d'outil et 300 s au démarrage.

**Skill** : Antigravity lit `.agents/skills/` dans l'espace de travail, et `~/.gemini/config/skills/` (app et IDE)
ou `~/.gemini/antigravity-cli/skills/` (CLI) pour l'utilisateur :

```bash
mkdir -p ~/.gemini/config/skills
ln -s /chemin/absolu/vers/studio/skills/studio ~/.gemini/config/skills/studio
```

Certaines installations plus anciennes utilisent encore `~/.gemini/antigravity/` au lieu de `~/.gemini/config/`. Si
le serveur n'apparaît pas, regardez lequel des deux dossiers existe chez vous.

---

### Gemini CLI

Doc officielle : [Gemini CLI, serveurs MCP](https://github.com/google-gemini/gemini-cli/blob/main/docs/tools/mcp-server.md).

```bash
gemini mcp add studio node /chemin/absolu/vers/studio/dist/mcp.js
```

Ou, dans `~/.gemini/settings.json` (ou `.gemini/settings.json` pour un projet) :

```json
{
  "mcpServers": {
    "studio": {
      "command": "node",
      "args": ["/chemin/absolu/vers/studio/dist/mcp.js"],
      "timeout": 600000
    }
  }
}
```

`timeout` s'exprime en millisecondes.

**Skill** : Gemini CLI charge les fichiers `GEMINI.md`, qui peuvent en importer d'autres avec `@`. Ajoutez cette
ligne à `~/.gemini/GEMINI.md` :

```markdown
@/chemin/absolu/vers/studio/skills/studio/SKILL.md
```

---

### Cursor

Doc officielle : [Cursor, MCP](https://docs.cursor.com/context/model-context-protocol).

Fichier `~/.cursor/mcp.json` (tous les projets) ou `.cursor/mcp.json` (un projet) :

```json
{
  "mcpServers": {
    "studio": {
      "command": "node",
      "args": ["/chemin/absolu/vers/studio/dist/mcp.js"]
    }
  }
}
```

Activez ensuite le serveur dans **Settings → MCP**. Il doit passer au vert et lister ses outils.

**Skill** : créez une règle (`.cursor/rules/studio.mdc`, ou une règle utilisateur dans les réglages) dont le texte
renvoie au skill, comme dans le [modèle d'instructions](#le-skill-ou-comment-lagent-apprend-à-monter) plus bas.

---

### VS Code (GitHub Copilot)

Doc officielle : [VS Code, serveurs MCP](https://code.visualstudio.com/docs/copilot/chat/mcp-servers).

Fichier `.vscode/mcp.json` dans votre espace de travail. Attention, la clé racine est `servers`, pas `mcpServers` :

```json
{
  "servers": {
    "studio": {
      "type": "stdio",
      "command": "node",
      "args": ["/chemin/absolu/vers/studio/dist/mcp.js"]
    }
  }
}
```

Pour tous vos espaces de travail : palette de commandes → **MCP: Open User Configuration**, même contenu. Le chat
doit être en mode **Agent** pour appeler les outils.

**Skill** : ajoutez le [modèle d'instructions](#le-skill-ou-comment-lagent-apprend-à-monter) à
`.github/copilot-instructions.md` ou à un fichier `AGENTS.md`.

---

### Windsurf

Doc officielle : [Windsurf, MCP](https://docs.windsurf.com/windsurf/cascade/mcp).

Fichier `~/.codeium/windsurf/mcp_config.json` :

```json
{
  "mcpServers": {
    "studio": {
      "command": "node",
      "args": ["/chemin/absolu/vers/studio/dist/mcp.js"]
    }
  }
}
```

Cliquez ensuite sur **Refresh** dans le panneau MCP de Cascade. **Skill** : une règle globale avec le
[modèle d'instructions](#le-skill-ou-comment-lagent-apprend-à-monter).

---

### Zed

Doc officielle : [Zed, MCP](https://zed.dev/docs/ai/mcp).

Dans `settings.json` (**zed: open settings**) :

```json
{
  "context_servers": {
    "studio": {
      "command": "node",
      "args": ["/chemin/absolu/vers/studio/dist/mcp.js"],
      "env": {}
    }
  }
}
```

**Skill** : une règle de la bibliothèque de règles (Rules Library) avec le
[modèle d'instructions](#le-skill-ou-comment-lagent-apprend-à-monter).

---

### Cline et Roo Code

Doc officielle : [Cline, MCP](https://docs.cline.bot/mcp/configuring-mcp-servers).

Panneau MCP → **Configure MCP Servers**, qui ouvre `cline_mcp_settings.json` :

```json
{
  "mcpServers": {
    "studio": {
      "command": "node",
      "args": ["/chemin/absolu/vers/studio/dist/mcp.js"],
      "timeout": 600,
      "disabled": false
    }
  }
}
```

Si le champ `timeout` est refusé par votre version, réglez le délai dans l'interface du serveur. **Skill** : une
règle (`.clinerules`) avec le [modèle d'instructions](#le-skill-ou-comment-lagent-apprend-à-monter).

---

### OpenCode

Doc officielle : [OpenCode, serveurs MCP](https://opencode.ai/docs/mcp-servers/).

Fichier `opencode.json` (projet) ou `~/.config/opencode/opencode.json` (utilisateur) :

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "studio": {
      "type": "local",
      "command": ["node", "/chemin/absolu/vers/studio/dist/mcp.js"],
      "enabled": true
    }
  }
}
```

**Skill** : ajoutez le [modèle d'instructions](#le-skill-ou-comment-lagent-apprend-à-monter) à `AGENTS.md`.

---

### N'importe quel autre client

Tout client compatible MCP accepte un serveur local en stdio. Il vous demandera, sous une forme ou une autre :

| Champ | Valeur |
|---|---|
| nom | `studio` |
| transport / type | `stdio` (ou « local », « command ») |
| commande | `node` (ou le chemin complet de `node`) |
| arguments | `["/chemin/absolu/vers/studio/dist/mcp.js"]` |
| variables d'environnement | facultatives, voir [plus bas](#variables-denvironnement) |
| délai d'outil | 600 s ou plus |

Deux capacités du client améliorent nettement le travail :

- **Les images dans les réponses d'outils.** `studio_qa` et `studio_reference` renvoient des planches contact en
  images. Si votre client ne les montre pas au modèle, l'agent peut ouvrir les fichiers indiqués dans la réponse
  (`work/<projet>/08-qa/sheet_*.png`) avec son outil de lecture de fichiers.
- **Les prompts MCP.** Les recettes et le questionnaire sont des prompts. Un client qui ne les affiche pas peut
  toujours appeler les outils `studio_recipes` et `studio_questionnaire`.

### Le skill, ou comment l'agent apprend à monter

Les outils disent à l'agent **ce qu'il peut faire**. Le skill `skills/studio/SKILL.md` lui dit **comment monter** :
l'ordre des étapes, comment relire un plan de coupe, quand retirer un effet, ce qu'il faut regarder sur une planche
contact, quand s'arrêter. Sans le skill, l'agent appelle les bons outils mais relit moins bien. Installez-le.

| Client | Installation |
|---|---|
| Claude Code | automatique dans le dossier studio ; sinon `ln -s <studio>/skills/studio ~/.claude/skills/studio` |
| Codex | `ln -s <studio>/skills/studio ~/.agents/skills/studio` |
| Antigravity | `ln -s <studio>/skills/studio ~/.gemini/config/skills/studio` (ou `.agents/skills/` dans l'espace de travail) |
| les autres | le modèle d'instructions ci-dessous, dans le fichier de règles ou d'instructions du client |

Un lien symbolique plutôt qu'une copie garde le skill à jour à chaque `git pull`.

**Modèle d'instructions**, pour les clients sans skills natifs :

```markdown
## Montage vidéo avec studio

Quand je demande de monter, couper, sous-titrer ou « monter » une vidéo face caméra, un rush ou un reel, utilise
les outils `studio_*` du serveur MCP studio. Avant le premier appel, lis entièrement
/chemin/absolu/vers/studio/skills/studio/SKILL.md et suis-le : tu es le monteur, studio propose, tu relis.
Les deux portes de revue (plan de coupe, planches contact de QA) sont obligatoires.
```

Si votre client sait importer un fichier (comme le `@` de Gemini CLI), importez directement `SKILL.md`.

### Variables d'environnement

À passer dans le bloc `env` de la configuration du serveur :

| Variable | Effet | Défaut |
|---|---|---|
| `STUDIO_WORK_DIR` | dossier des projets | `<studio>/work` |
| `STUDIO_RENDER_WORKERS` | nombre de workers Chrome au rendu (`auto` ou un entier) | choisi par HyperFrames |
| `HYPERFRAMES_BROWSER_PATH` | un Chrome déjà installé, au lieu de chrome-headless-shell | — |

studio force de lui-même `HYPERFRAMES_NO_TELEMETRY=1`, `DO_NOT_TRACK=1` et `HYPERFRAMES_SKIP_SKILLS=1` sur chaque
processus qu'il lance. Vous n'avez rien à faire pour que rien ne sorte de la machine.

Sur un portable à 4 cœurs, plus de workers ralentit le rendu (1 worker : 134 s, 2 : 141 s, 3 : 165 s pour 17 s de
vidéo), car le rendu logiciel occupe déjà tous les cœurs. N'augmentez `STUDIO_RENDER_WORKERS` que sur une grosse
machine.

### Windows et WSL2

studio tourne dans WSL2, et votre client peut tourner côté Windows. Le client lance alors le serveur à travers
`wsl` :

```json
{
  "mcpServers": {
    "studio": {
      "command": "wsl",
      "args": ["-e", "bash", "-lc", "node /home/vous/studio/dist/mcp.js"]
    }
  }
}
```

`bash -lc` charge votre profil, et donc le `node` de nvm. Les chemins de rushs sont alors des chemins **Linux**
(`/home/vous/videos/rush.mp4`, ou `/mnt/c/Users/vous/Videos/rush.mp4` pour un fichier Windows). Cette configuration
n'est pas testée par le projet : si vous la faites marcher avec un client précis, une
[issue](https://github.com/Cheikh-Nakamoto/reelforge/issues) ou une PR qui complète cette section est la bienvenue.

Plus simple encore : lancez un client en ligne de commande (Claude Code, Codex, Gemini CLI) **dans** WSL2.

### Vérifier que tout est branché

Dans votre client, demandez :

> Lance studio_doctor et studio_list_styles.

Vous devez obtenir la liste des contrôles (voir [Installer](Installation#6-vérifier-avec-doctor)) et les trois
styles `cinematic`, `reel-dynamique` et `tech-explainer`. Si c'est le cas, passez au
[premier montage](Premier-montage).

Si le serveur n'apparaît pas ou échoue au démarrage, lancez-le vous-même pour voir l'erreur :

```bash
node /chemin/absolu/vers/studio/dist/mcp.js
```

Un serveur sain ne répond rien et attend des messages sur son entrée : quittez avec Ctrl-C. Une erreur s'affiche au
contraire tout de suite, par exemple `Cannot find module` si `dist/` n'est pas compilé (`npm install`). Les autres
cas sont dans [Dépannage](Dépannage-et-FAQ#le-client-ne-voit-pas-studio).



## Les outils et les prompts, un par un

Le serveur `studio` (`dist/mcp.js`, transport stdio) expose 22 outils et des prompts. Cette page les décrit tous,
dans l'ordre d'un montage. La source fait foi : [`src/mcp.ts`](https://github.com/Cheikh-Nakamoto/reelforge/blob/main/src/mcp.ts).

### Conventions

- **Job** : l'outil lance un calcul en arrière-plan et répond aussitôt avec `{ job, label, status, log, … }`.
  Interrogez `studio_status { project }` jusqu'à `status: "done"` (ou `"error"`). Un seul job tourne à la fois par
  projet.
- **Synchrone** : l'outil travaille pendant l'appel et renvoie le résultat.
- **Erreurs** : une erreur revient comme un résultat d'outil lisible, `isError: true` et le texte
  `Erreur : <message>`, jamais comme une panne du protocole. L'agent peut la lire et corriger.
- **Journal** : chaque appel, sauf les outils de consultation listés plus bas, est ajouté à
  `work/<projet>/events.jsonl` avec ses arguments ([tableau de bord](Tableau-de-bord)).
  Consultation non journalisée : `studio_status`, `studio_list_styles`, `studio_list_projects`, `studio_doctor`,
  `studio_recipes`, `studio_questionnaire`.
- `project` est toujours le nom d'un projet : tiré du nom de fichier du rush, en minuscules avec des tirets.
- `formats` vaut `["16x9"]`, `["9x16"]` ou les deux (défaut : les formats du projet).

### Vue d'ensemble

| Outil | Rôle | Mode |
|---|---|---|
| [`studio_doctor`](#studio_doctor) | vérifier la chaîne d'outils locale | synchrone |
| [`studio_dashboard`](#studio_dashboard) | démarrer le tableau de bord, renvoyer son URL | synchrone |
| [`studio_list_styles`](#studio_list_styles) | lister les styles | synchrone |
| [`studio_list_projects`](#studio_list_projects) | lister les projets | synchrone |
| [`studio_questionnaire`](#studio_questionnaire) | les questions du questionnaire | synchrone |
| [`studio_recipes`](#studio_recipes) | lister les recettes | synchrone |
| [`studio_recipe_preview`](#studio_recipe_preview) | ce que donnent une recette ou des réponses | synchrone |
| [`studio_reference`](#studio_reference) | mesurer une vidéo de référence | job, puis synchrone |
| [`studio_create_project`](#studio_create_project) | ingestion, transcription, plan de coupe | job |
| [`studio_status`](#studio_status) | état d'un projet et de ses jobs | synchrone |
| [`studio_cut_review`](#studio_cut_review) | lire et corriger le plan de coupe | synchrone |
| [`studio_fix_words`](#studio_fix_words) | corriger des mots mal entendus | synchrone |
| [`studio_cut_apply`](#studio_cut_apply) | approuver la coupe, rendre `cut.mp4` | synchrone (long) |
| [`studio_beats`](#studio_beats) | proposer, lire, remplacer le motion design | job (`propose`) / synchrone |
| [`studio_produce`](#studio_produce) | détourage → beats → compose → audio → rendu → QA | job |
| [`studio_step`](#studio_step) | relancer une étape tardive | job |
| [`studio_qa`](#studio_qa) | planches contact et mesures | synchrone |
| [`studio_assemble`](#studio_assemble) | plusieurs rushs en une vidéo | job |
| [`studio_recipe_save`](#studio_recipe_save) | garder un montage comme recette | synchrone |
| [`studio_tickets`](#studio_tickets) | proposer, lire, remplacer les tickets | synchrone |
| [`studio_ticket_next`](#studio_ticket_next) | le prochain ticket prêt | synchrone |
| [`studio_ticket_close`](#studio_ticket_close) | fermer un ticket | synchrone |

---

### Mise en route

#### `studio_doctor`

Vérifie Node, FFmpeg, Parakeet, whisper.cpp, les poids de détourage, Chrome, les bruitages, la police emoji et les
styles, et donne la commande qui répare chaque manque. Sans paramètre. Renvoie le texte de
[`studio doctor`](CLI#doctor).

#### `studio_dashboard`

Démarre le tableau de bord (une seule fois par serveur) et renvoie son URL.

| Paramètre | Type | Défaut |
|---|---|---|
| `port` | entier | 4600 |

#### `studio_list_styles`

Liste les styles de `styles/*.yaml` : polices, couleurs, rythme, types d'animation. Sans paramètre.

#### `studio_list_projects`

Liste les projets de `work/`. Sans paramètre.

### Choisir un montage

#### `studio_questionnaire`

Renvoie les questions (type, plateforme, ton, sous-titres, rythme, matière, extras) et leurs options. L'agent les
pose toutes en une fois, puis passe les réponses à `studio_recipe_preview` ou à `studio_create_project`. Sans
paramètre.

#### `studio_recipes`

Liste les recettes : `name`, `title`, `description`, `style`, `formats`, `structure`. Sans paramètre.

#### `studio_recipe_preview`

Ce qu'une recette ou des réponses au questionnaire donnent : style, overrides, formats et brief à suivre.

| Paramètre | Type | Sens |
|---|---|---|
| `recipe` | chaîne | nom d'une recette |
| `answers` | objet `{ id: label \| [labels] }` | réponses au questionnaire |

#### `studio_reference`

Mesure une vidéo de référence : coupes par seconde, flashs, stroboscopes, zoom punchs, escaliers de zooms,
secousses, whip pans, et son look (luminosité, saturation, contraste, letterbox). Analyse de pixels locale, sans
modèle et sans envoi.

| Paramètre | Type | Sens |
|---|---|---|
| `file` | chaîne, obligatoire | chemin de la vidéo |
| `saveRecipe` | `{ name, style, title?, description? }` | en faire aussi une recette ; `name` en minuscules et tirets |

**Premier appel** sur un fichier : lance un job sous le projet `_references`. Interrogez
`studio_status { project: "_references", job }`, puis rappelez `studio_reference`. **Appels suivants** (analyse en
cache) : renvoie les raisons, les mesures (`per10s`, `look`, `events`), les `overrides` qui reproduisent cette
énergie, et une image avec une vignette par plan. Les sous-titres ne sont pas mesurés : choisissez le look en
regardant l'image.

### Le montage

#### `studio_create_project`

Crée un projet depuis un rush : ingestion (rotation, cadence constante, normalisation), transcription mot à mot,
plan de coupe, tickets par défaut. **Job.**

| Paramètre | Type | Sens | Défaut |
|---|---|---|---|
| `source` | chaîne, obligatoire | chemin du rush (mp4, mov, mkv) ; **absolu** de préférence | — |
| `style` | chaîne | nom de style ; inutile avec une recette | — |
| `recipe` | chaîne | nom de recette : fixe style, overrides, formats | — |
| `answers` | objet | réponses au questionnaire : choisit et ajuste une recette | — |
| `name` | chaîne | nom du projet | tiré du nom de fichier |
| `engine` | `hybrid` \| `parakeet` \| `whisper` | moteur de transcription | `hybrid` |
| `language` | chaîne (ISO) | whisper seulement : langue parlée | `fr` |
| `model` | chaîne | whisper seulement : modèle whisper.cpp | `large-v3-turbo` |
| `like` | chaîne | vidéo de référence dont l'énergie passe par-dessus le style | — |

Il faut au moins un `style`, une `recipe` ou des `answers`. La réponse contient `project`, le job, et le `brief` de
la recette, que l'agent doit suivre.

#### `studio_status`

État du projet : étapes en cache, état du plan de coupe, et les trois derniers jobs avec leurs 25 dernières lignes
de journal.

| Paramètre | Type | Sens |
|---|---|---|
| `project` | chaîne, obligatoire | projet |
| `job` | chaîne | un identifiant de job précis |

#### `studio_cut_review`

Affiche le plan de coupe : la transcription avec les mots retirés barrés (hésitations, bégaiements, prises ratées,
pauses resserrées) et les identifiants des mots. Avec des paramètres de correction, il recalcule le plan. Les
corrections s'accumulent.

| Paramètre | Type | Sens |
|---|---|---|
| `project` | chaîne, obligatoire | projet |
| `remove` | `["w12", …]` | mots à couper |
| `restore` | `["w31", …]` | mots à garder malgré les heuristiques |
| `minPause` | nombre (s) | les pauses plus longues sont resserrées |
| `keep` | nombre (s) | respiration gardée de chaque côté d'une pause resserrée |
| `words` | booléen | renvoie aussi la liste `id  début  [✂ ]texte`, pour des corrections précises |

#### `studio_fix_words`

Corrige une fois pour toutes des mots mal entendus dans la transcription (marques, URL, noms). Les sous-titres et les
graphiques, comme la barre d'URL, prennent la bonne orthographe. Pour un assemblage, corrigez le projet de la
partie.

| Paramètre | Type | Sens |
|---|---|---|
| `project` | chaîne, obligatoire | projet |
| `replace` | objet, obligatoire | `{ "mal entendu": "correct" }` |

#### `studio_cut_apply`

Approuve le plan de coupe et rend `cut.mp4`, à l'image près, avec des fondus audio de 12 ms. **Synchrone et long**
(environ 50 s pour 30 s de rush) : réglez le délai d'outil de votre client à 600 s. Renvoie `cutVideo`, le nombre de
mots, `cached`, et `next: "studio_produce"`.

| Paramètre | Type |
|---|---|
| `project` | chaîne, obligatoire |

#### `studio_beats`

Lit ou modifie le plan de motion design (`beats.json`) : groupes de sous-titres, mots derrière, graphiques,
effets, bruitages, en secondes sur la timeline coupée. Format : [Fichiers d'un projet](Fichiers-du-projet#beatsjson).

| Paramètre | Type | Sens |
|---|---|---|
| `project` | chaîne, obligatoire | projet |
| `action` | `propose` \| `show` \| `set` | voir ci-dessous |
| `beats` | objet | pour `set` : l'objet complet, tel que `show` le renvoie, corrigé |

- `propose` : **job**. Survol du détourage, puis détourage à pleine cadence des fenêtres candidates, et
  remplacement des instables. Renvoie un résumé.
- `show` : renvoie `beats.json`.
- `set` : valide et remplace `beats.json`. Renvoie un résumé, ou l'erreur de validation.

#### `studio_produce`

**Job** qui enchaîne survol du détourage, proposition des beats (seulement s'il n'en existe pas encore),
composition, `lint`/`check`, audio, rendu et QA. Il ne s'arrête nulle part : pour relire les beats d'abord, passez
par `studio_beats`, puis appelez `studio_produce`, qui garde les beats existants.

| Paramètre | Type | Sens | Défaut |
|---|---|---|---|
| `project` | chaîne, obligatoire | projet | — |
| `formats` | `["16x9", "9x16"]` | formats | ceux du projet |
| `quality` | `draft` \| `standard` \| `high` | qualité du rendu | `standard` |
| `repropose` | booléen | recalcule les beats même s'ils existent (**perd les corrections**) | `false` |

#### `studio_step`

Relance une étape tardive en arrière-plan, par exemple après avoir modifié les beats ou un style. **Job.**

| Paramètre | Type | Sens |
|---|---|---|
| `project` | chaîne, obligatoire | projet |
| `step` | `compose` \| `audio` \| `render` \| `qa` | étape |
| `formats` | liste | formats |
| `force` | booléen | ignore le cache |

`qa` rend d'abord ce qui manque, puis vérifie.

#### `studio_qa`

Renvoie, pour chaque export, la planche contact **en image** (une vignette par seconde, horodatée), avec les
fichiers, le volume, la durée et les avertissements.

| Paramètre | Type | Sens |
|---|---|---|
| `project` | chaîne, obligatoire | projet |
| `mattePreview` | booléen | ajoute l'aperçu du détourage sur fond magenta |

#### `studio_assemble`

Monte plusieurs rushs en **une** vidéo. **Job.** Il prépare chaque partie. Tant que la coupe d'une partie n'est pas
relue, il s'arrête et liste les parties concernées : relisez chacune (`studio_cut_review`, `studio_cut_apply`),
puis rappelez-le. Une fois l'assemblage fait, continuez avec `studio_beats` puis `studio_produce` sur
`project = spec.name`.

| Paramètre | Type |
|---|---|
| `spec` | objet, obligatoire : voir [Assembler plusieurs rushs](Multi-rushs-et-longs-montages#la-spécification) |

#### `studio_recipe_save`

Enregistre un projet validé comme recette (`recipes/<name>.yaml`) : style, overrides, formats, structure et brief.

| Paramètre | Type | Sens |
|---|---|---|
| `project` | chaîne, obligatoire | projet |
| `name` | chaîne, obligatoire | nom de fichier, minuscules et tirets |
| `title`, `description` | chaînes | affichage |
| `prompt` | chaîne | le brief ; un brouillon est écrit d'après le projet s'il est omis |

### Tickets

Voir [Longs montages : les tickets](Multi-rushs-et-longs-montages).

#### `studio_tickets`

| Paramètre | Type | Sens |
|---|---|---|
| `project` | chaîne, obligatoire | projet |
| `action` | `propose` \| `show` \| `set` | `propose` réécrit le découpage par défaut en gardant les tickets faits ; `show` renvoie le tableau et chaque ticket ; `set` remplace tous les tickets ouverts |
| `tickets` | liste | pour `set` : chaque ticket en markdown (comme `show`) ou `{ id, title, dependsOn?, checkpoint?, context?, done? }` ; identifiants uniques, dépendances connues, pas de cycle |

#### `studio_ticket_next`

Le prochain ticket prêt (ouvert, toutes ses dépendances faites), entier, en markdown. Un `checkpoint` renseigné
signale une porte de revue : demandez à l'utilisateur avant de fermer le ticket. Renvoie `id: null` avec la raison
quand rien n'est prêt.

| Paramètre | Type |
|---|---|
| `project` | chaîne, obligatoire |

#### `studio_ticket_close`

| Paramètre | Type | Sens | Défaut |
|---|---|---|---|
| `project` | chaîne, obligatoire | projet | — |
| `id` | chaîne, obligatoire | par exemple `0003` | — |
| `result` | chaîne, obligatoire | 2–3 lignes : ce qui a changé, ce qui a été vérifié, ce qui reste | — |
| `status` | `fait` \| `ouvert` | `ouvert` laisse le ticket ouvert pour la session suivante | `fait` |
| `reprise` | chaîne | avec `ouvert` : où reprendre | `result` |

Renvoie le statut et le ticket suivant.

---

### Prompts

Les prompts apparaissent comme des commandes sélectionnables dans les clients qui les gèrent. Dans Claude Code :
`/mcp__studio__<nom>`.

| Prompt | Arguments | Ce qu'il demande à l'agent |
|---|---|---|
| un par recette (`demo-produit`, `reel-viral`, `storytelling`, et les vôtres) | `rushes` (chemins séparés par des virgules), `notes` facultatif | monter avec cette recette et suivre son brief, puis les trois relectures du skill |
| `questionnaire` | `rushes` | poser le questionnaire en une fois, montrer le résultat, lancer le montage |
| `ticket` | `project`, `id` facultatif | faire le prochain ticket (ou celui nommé) dans une session neuve, et finir en trois lignes : livré, vérifié, reste |
| `tickets` | `project` | piloter la boucle des tickets : un sous-agent neuf par ticket, arrêt et question à chaque checkpoint |

Les prompts de recettes sont enregistrés au démarrage du serveur : une recette ajoutée apparaît au redémarrage du
client.

## Exemples réels, outil par outil

Les appels ci-dessous sont **copiés d'une vraie session** (Claude Code, le 2026-12-09, montage du rush
`mesure-mcp.mp4` de 29,6 s), raccourcis là où ils étaient trop longs (`…`). Le chemin de l'utilisateur est remplacé
par `/home/moi`. Le coût en tokens de chaque étape est sur la page [Tokens et coûts](Tokens-et-coûts).

### `studio_dashboard`

```json
{}
```
```text
Tableau de bord : http://127.0.0.1:4600/
```

### `studio_doctor`

Sans paramètre. Il renvoie la même liste que `node dist/cli.js doctor` (voir [CLI](CLI#doctor)). Sur la machine de
mesure, un seul contrôle était en ✗ : les bruitages, voir
[Dépannage](Dépannage-et-FAQ#doctor-marque--sfx-library--en--alors-que-les-bruitages-sont-là).

### `studio_list_styles`

Sans paramètre. Réponse (le nom et la description de chaque style, comme `node dist/cli.js styles`) :

```text
cinematic	Rythme posé, sous-titres serif qui montent mot à mot, un seul mot derrière le sujet en capitales espacées, étalonnage contrasté, grain et bandes 2.39 en 16:9.
reel-dynamique	Reel nerveux : coupes serrées, zooms alternés à chaque coupe, sous-titres 2 mots en capitales au centre, jusqu'à 3 mots géants derrière le sujet, couleurs vives et SFX marqués.
tech-explainer	Explication claire : sous-titres en boîte, panneaux et compteurs en monospace, pastilles sur les mots-clés (étapes, pièges, notions), image propre et légers zooms aux coupes.
```

### `studio_questionnaire`

```json
{}
```
```json
{
  "questions": [
    {
      "id": "type",
      "question": "Quel type de vidéo veux-tu ?",
      "multi": false,
      "options": [
        { "label": "Démo produit / tutoriel", "description": "Tu montres un site, une appli ou une méthode ; clarté avant tout.", "recipe": "demo-produit" },
        { "label": "Reel viral", "description": "Court, nerveux, beaucoup de mouvement, pour TikTok / Reels / Shorts.", "recipe": "reel-viral" },
        { "label": "Storytelling / témoignage", "description": "Tu racontes ; rythme posé, image soignée.", "recipe": "storytelling" },
        { "label": "Annonce / promo", "description": "Un message fort à faire retenir (lancement, offre, événement).", "recipe": "reel-viral", "overrides": { … } }
      ]
    },
    …
  ]
}
```

Environ 7 000 caractères : c'est la plus grosse réponse de la mise en route. Pour l'éviter, donnez les réponses
dans la demande : l'agent passe directement à `studio_recipe_preview`.

### `studio_recipe_preview`

```json
{ "answers": { "type": "Reel viral", "plateforme": "Les deux", "ton": "Énergique", "sous-titres": "Gras qui claque",
  "rythme": "Serré", "matiere": ["Face caméra"], "extras": ["Mots derrière moi"] } }
```
```json
{
  "recipe": "reel-viral",
  "style": "reel-dynamique",
  "overrides": {
    "effects": { "maxPer10s": 3, "intensity": 1.1 },
    "motion": { "jumpZoom": 1.1 },
    "captions": { "enabled": true, "look": "bold", "animation": "slam", "uppercase": true, "emojis": true },
    "rhythm": { "minPause": 0.25, "keep": 0.07 },
    "behind": { "enabled": true, "max": 2 }
  },
  "formats": ["16x9", "9x16"],
  "brief": "Monte un reel nerveux qui accroche dès la première seconde.\n- Coupes serrées, une idée par plan ; …"
}
```

### `studio_recipes`

Sans paramètre. Il liste les recettes livrées et celles que vous avez enregistrées avec `studio_recipe_save`. La
même liste en CLI (`node dist/cli.js recipes`) : nom, style, formats, description.

```text
demo-produit	tech-explainer	9x16	Montrer un site, une appli ou une méthode, clairement, avec le visage en bulle sur l'écran.
reel-viral	reel-dynamique	9x16	Court et nerveux, pour TikTok, Reels et Shorts.
storytelling	cinematic	16x9+9x16	Raconter une histoire, rythme posé, image soignée.
```

Les formats de la recette sont ajustés par le questionnaire : avec « Les deux », `reel-viral` passe en 16:9 et 9:16
(voir `studio_recipe_preview` ci-dessus).

### `studio_create_project`

```json
{ "source": "/home/moi/reelforge/rushs/mesure-mcp.mp4",
  "answers": { "type": "Reel viral", "plateforme": "Les deux", … } }
```
```json
{
  "project": "mesure-mcp",
  "job": "432b44b3",
  "label": "create",
  "status": "running",
  "log": ["18:24:47 [ingest] /home/moi/reelforge/rushs/mesure-mcp.mp4"],
  "brief": "Monte un reel nerveux qui accroche dès la première seconde.\n…\n\nRéponses au questionnaire :\n- type: Reel viral\n…"
}
```

L'outil répond tout de suite : l'ingest, la transcription et le plan de coupe tournent dans le job `432b44b3`
(2 min 34 sur la machine de mesure).

### `studio_status`

Avec un projet seul, il renvoie la fiche du projet et l'état des huit étapes :

```json
{ "project": "mesure-mcp" }
```
```json
{
  "project": "mesure-mcp",
  "meta": { "name": "mesure-mcp", "source": "/home/moi/reelforge/rushs/mesure-mcp.mp4", "style": "reel-dynamique",
            "createdAt": "2026-12-09T18:24:47.784Z", "overrides": { … }, "recipe": "reel-viral", "formats": ["16x9", "9x16"] },
  "steps": [
    { "step": "ingest", "done": false, "seconds": null, "finishedAt": null },
    …
  ]
}
```

Avec un `job`, il renvoie le journal de ce job :

```json
{ "project": "mesure-mcp", "job": "7adb939c" }
```
```json
{
  "job": "7adb939c",
  "label": "beats",
  "status": "running",
  "log": [
    "18:41:20 [matte] fenêtre 10.97–12.82 s…",
    "18:44:56 [matte] fenêtre 10.97–12.82 s : ok (216.6s, oscillation 0.007)",
    "18:44:56 [matte] fenêtre 2.18–4.03 s…"
  ]
}
```

**Erreur**, projet inconnu :

```json
{ "project": "projet-inexistant" }
```
```text
Erreur : Unknown project "projet-inexistant". Known: …
```

### `studio_cut_review`

```json
{ "project": "mesure-mcp", "words": true }
```
```markdown
# Plan de coupe

Durée source **29.6 s** → montée **19.4 s** (10.2 s retirées, 10 plans). Statut : **en attente de validation**.

## Texte

Les mots ~~barrés~~ sont retirés. `‖` marque une coupe de silence.

Aujourd'hui, je vais vous montrer comment monter une vidéo. ‖ La première chose, c'est le son. ~~Le~~ ~~budget~~
~~est~~ ~~de~~ ~~30.~~ ~~Non,~~ ~~attends,~~ ~~je~~ ~~recommence.~~ Le budget est de 50 euros par mois. …

## Coupes

| Début | Fin | Raison | Mots (ids) |
|---|---|---|---|
| 0:08.08 | 0:10.24 | prise ratée | Le budget est de 30. (w15…w19) |
| 0:10.56 | 0:13.12 | reprise annoncée | Non, attends, je recommence. (w20…w23) |

## Plans conservés

0:00.00→0:02.97 · 0:04.38→0:07.72 · 0:13.12→0:15.42 · …
```

### `studio_beats`

`propose` lance un job (le détourage fin des fenêtres de mots derrière, puis la proposition) :

```json
{ "project": "mesure-mcp", "action": "propose" }
```
```json
{ "job": "7adb939c", "label": "beats", "status": "running", "log": [] }
```

`show` renvoie tout le `beats.json` (13 500 caractères pour 16,8 s de vidéo) :

```json
{ "project": "mesure-mcp", "action": "show" }
```
```json
{
  "duration": 16.767,
  "captions": [
    { "id": "cap0", "start": 0.1, "end": 0.78, "words": [{ "id": "w0", "text": "Aujourd'hui,", "start": 0, "end": 0.8 }], "emphasis": 0 },
    …
  ],
  …
}
```

`set` remplace le plan et renvoie un résumé lisible :

```json
{ "project": "mesure-mcp", "action": "set", "beats": { "duration": 16.767, "captions": [ … ], … } }
```
```text
Durée 16.8 s · 28 groupes de sous-titres · 2 mot(s) derrière · 3 motion graphic(s) · 8 effet(s) · 13 SFX
  derrière  2.48–3.78  « vidéo » (score 0.814)
  derrière  11.27–12.57  « 2000 » (score 1.168)
  scène     5.01–7.43  « Le budget est de 50 euros par mois. »
  fx ladder    0.15–1.15  prise longue (3.0 s)
  fx zoomPunch 2.48–2.93  mot derrière « vidéo »
  fx strobe    7.63–7.98  « Attention » crié, au retour du visage après la scène
  fx flash     13.53–13.81  coupe
  hook      0.15–2.45  « Monter une vidéo »
  callout   8.37–9.70  « piège »
  badge     14.42–15.60  « gratuit »
  caméra dolly  0.65–2.05  sur mg0 accroche « Monter une vidéo » : on entre dans l'idée
```

### `studio_produce`

```json
{ "project": "mesure-mcp", "quality": "high" }
```
```json
{ "job": "3f8836c0", "label": "produce", "status": "running", "log": [] }
```

Le job enchaîne composition, audio, rendu des formats et QA. Son journal, lu avec `studio_status`, commence par
les étapes déjà en cache :

```text
18:51:22 [cut] cache — cut.mp4
18:51:22 [matte] relevé du sujet à 1 img/s…
18:51:22 [matte] cache — sujet présent sur 100 % des images
```

Pendant le rendu, HyperFrames peut avertir que des vidéos ont peu d'images clés (`sparse keyframes`). C'est un
avertissement du compilateur : le rendu se termine quand même.

### `studio_qa`

```json
{ "project": "mesure-mcp", "mattePreview": true }
```
```json
{
  "files": [
    { "format": "16x9", "file": "/home/moi/reelforge/work/mesure-mcp/07-render/mesure-mcp_16x9.mp4",
      "sheet": "/home/moi/reelforge/work/mesure-mcp/08-qa/sheet_16x9.png", "duration": 16.77, "width": 1920, "height": 1080,
      "loudness": { "integrated": -15.9, "truePeak": -3.8, "lra": 1.1 } },
    { "format": "9x16", … "width": 1080, "height": 1920, … }
  ],
  "warnings": []
}
```

suivi des images : les planches contact des deux formats, et avec `mattePreview` l'aperçu du détourage. Dans
cette session, l'agent a ensuite retiré les mots derrière ; la QA suivante le signale dans `warnings` :

```json
"warnings": ["Mots derrière retirés : le détourage laisse le téléphone tenu dans le décor, les lettres passaient sur l'écran de l'appli."]
```

### Ce que la session a montré

- **Les outils longs répondent tout de suite** (`studio_create_project`, `studio_beats propose`, `studio_produce`) avec
  un `job` ; on suit avec `studio_status`. `studio_cut_apply` est l'exception : il rend `cut.mp4` pendant l'appel
  (environ 40 s pour 30 s de rush).
- **Les réponses qui grossissent avec la durée** sont `studio_cut_review` avec `words: true` et `studio_beats show` :
  ce sont elles qui remplissent le contexte de l'agent sur un long rush.
- **En session sans tête** (`claude -p`), personne ne répond aux questions de l'agent : la consigne de la mesure lui
  disait de décider seul aux portes de revue (commande complète sur [Tokens et coûts](Tokens-et-coûts#la-mesure)).
  La session s'est aussi terminée pendant le dernier rendu, sans relire la dernière QA.
