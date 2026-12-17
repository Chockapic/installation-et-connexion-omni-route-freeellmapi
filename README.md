# Installation et connexion d'OmniRoute et FreeLLMAPI

Guide pour débutant, testé sur **CachyOS** (Arch Linux) avec le shell **fish**.

**Objectif :** Claude Code utilise ton abonnement Claude, et bascule tout seul sur des
modèles gratuits quand ta limite est atteinte.

```
Claude Code → OmniRoute (:20128) → 1. ton abonnement Claude
                                  → 2. FreeLLMAPI (:3001) quand la limite est atteinte
```

- [OmniRoute](https://github.com/cheaper-inference/OmniRoute) : routeur IA, un seul
  endpoint, bascule automatique entre fournisseurs.
- [FreeLLMAPI](https://github.com/tashfeenahmed/freellmapi) : regroupe des fournisseurs
  LLM gratuits derrière une seule adresse compatible OpenAI. Le projet se présente comme
  destiné à l'expérimentation personnelle.

## Contenu de ce dépôt

| Fichier | Rôle |
|---|---|
| `systemd/freellmapi.service` | Lance FreeLLMAPI automatiquement à l'ouverture de session |
| `systemd/omniroute.service` | Lance OmniRoute automatiquement, après FreeLLMAPI |
| `claude/settings.json.exemple` | Bloc à ajouter dans `~/.claude/settings.json` |

## 1. Prérequis

```bash
sudo pacman -S nodejs npm git
```

Vérifie que `node -v` affiche une version 22 ou plus.

Pour installer des paquets npm globaux sans `sudo` :

```bash
npm config set prefix ~/.npm-global
fish_add_path -U ~/.npm-global/bin
```

## 2. Installer FreeLLMAPI

```bash
mkdir -p ~/scientific-ai && cd ~/scientific-ai
git clone https://github.com/tashfeenahmed/freellmapi.git
cd freellmapi
printf "ENCRYPTION_KEY=%s\nPORT=3001\n" "$(openssl rand -hex 32)" > .env
npm install
npm run build
```

Le fichier `.env` contient ta clé de chiffrement : ne le partage jamais et ne le mets pas
sur GitHub.

## 3. Installer OmniRoute

```bash
npm install -g --ignore-scripts --include=optional omniroute
```

Les avertissements `ERESOLVE` pendant l'installation sont sans importance.

## 4. Lancer les deux automatiquement (systemd)

Copie les fichiers de service de ce dépôt, puis active-les :

```bash
mkdir -p ~/.config/systemd/user
cp systemd/freellmapi.service systemd/omniroute.service ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now freellmapi.service omniroute.service
```

Les fichiers supposent FreeLLMAPI dans `~/scientific-ai/freellmapi`, Node dans
`/usr/bin/node` et OmniRoute dans `~/.npm-global/bin`. Adapte les chemins sinon.

Si un `npm run dev` de FreeLLMAPI tourne déjà, arrête-le avant : il occupe le port 3001.

Vérifie :

```bash
systemctl --user status freellmapi omniroute
```

## 5. Configurer FreeLLMAPI

1. Ouvre http://localhost:3001 et crée ton compte.
2. Va dans **Keys** et copie la **unified key** (en haut de la page).
3. Ajoute des clés gratuites de fournisseurs pour avoir plus de tokens : Gemini (Google AI
   Studio), Groq, OpenRouter, NVIDIA NIM, Cerebras, Mistral, Cohere. Sans clé, seuls
   quelques fournisseurs « keyless » sont actifs.
   - Mistral exige d'activer un plan (même gratuit) dans sa console, sinon la clé est
     refusée (« You need a subscription »).
4. Gemini peut être lent avec les gros prompts de Claude Code. Ajoute dans le `.env` de
   FreeLLMAPI, puis redémarre le service :

   ```
   PROVIDER_TIMEOUT_GOOGLE=180000
   ```

Ajouter des clés sans le dashboard : écris-les dans un fichier JSON (lisible par toi seul),
démarre FreeLLMAPI une fois avec `FREEAPI_CONFIG_PATH` pointant dessus, puis supprime le
fichier. Les clés restent chiffrées dans la base.

```json
{ "keys": [ { "platform": "google", "key": "TA_CLE", "enabled": true } ] }
```

Identifiants des fournisseurs : `google`, `groq`, `openrouter`, `mistral`, `nvidia`, …

## 6. Configurer OmniRoute

1. Ouvre http://localhost:20128 et choisis un mot de passe.
2. **API Keys** : crée une clé OmniRoute et garde-la (elle ne s'affiche qu'une fois).
3. **Providers → Connect Claude Code** : connecte ton abonnement Claude (OAuth). Les
   modèles apparaissent sous la forme `cc/claude-...`.
4. **Providers → Add OpenAI Compatible** : ajoute FreeLLMAPI.
   - Nom : `FreeLLMAPI`
   - Préfixe : `freellm`
   - API Type : Chat Completions
   - Base URL : `http://localhost:3001/v1`
   - Puis **Add Connection** avec la unified key de FreeLLMAPI.
5. **Combos** : crée trois combos (stratégie `priority`), un par niveau de Claude :

   | Combo | 1. Abonnement | 2. Gratuit | 3. Dernier secours |
   |---|---|---|---|
   | `opus-puis-gratuit` | `cc/claude-opus-5-5` | `freellm/auto:smart` | `freellm/auto` |
   | `claude-puis-gratuit` | `cc/claude-sonnet-5-5` | `freellm/auto:smart` | `freellm/auto` |
   | `haiku-puis-gratuit` | `cc/claude-haiku-5-5` | `freellm/auto:fast` | `freellm/auto` |

   - `freellm/auto:smart` : chaîne gratuite triée du modèle le plus intelligent au moins
     intelligent, en sautant les modèles en panne ou sans quota.
   - `freellm/auto:fast` : la même chaîne triée par vitesse, pour les petites tâches de
     fond de Claude Code.

Quand la requête contient des outils (c'est le cas de Claude Code), FreeLLMAPI ne choisit
que des modèles qui savent les appeler.

En ligne de commande :

```bash
omniroute combo create opus-puis-gratuit --strategy priority --models "cc/claude-opus-5-5,freellm/auto:smart,freellm/auto"
omniroute combo create claude-puis-gratuit --strategy priority --models "cc/claude-sonnet-5-5,freellm/auto:smart,freellm/auto"
omniroute combo create haiku-puis-gratuit --strategy priority --models "cc/claude-haiku-5-5,freellm/auto:fast,freellm/auto"
```

## 7. Brancher Claude Code

Ajoute le bloc de `claude/settings.json.exemple` dans `~/.claude/settings.json`, en
gardant tes autres réglages et en remplaçant `TA_CLE_OMNIROUTE` par ta clé OmniRoute.
Pas de `/v1` à la fin de l'URL.

Vérifie que le JSON est valide :

```bash
jq . ~/.claude/settings.json
```

Les trois lignes `ANTHROPIC_DEFAULT_*_MODEL` sont indispensables : sans elles, Claude Code
demande `claude-opus-…`, `claude-sonnet-…` ou `claude-haiku-…`, qu'OmniRoute envoie
directement à ton abonnement, sans secours gratuit. Avec elles, chaque niveau passe par
son combo, et un simple `claude` suffit :

```bash
claude
```

## 8. Tester

```bash
curl http://localhost:20128/v1/chat/completions \
  -H "Authorization: Bearer TA_CLE_OMNIROUTE" \
  -H "Content-Type: application/json" \
  -d '{"model":"claude-puis-gratuit","messages":[{"role":"user","content":"Dis bonjour"}]}'
```

Pour tester le basculement sans attendre ta limite, crée un combo dont le premier modèle
n'existe pas (par exemple `cc/modele-inexistant,freellm/auto:smart`) : la réponse doit venir de
FreeLLMAPI. Supprime-le ensuite.

## À savoir

- **Fournisseurs à éviter** : DuckDuckGo AI Chat et Cloudflare AI Playground, dans
  OmniRoute, ne marchent qu'avec un navigateur automatisé (Playwright) et répondent
  sinon en erreur 503. Ils pilotent le site web de ces services, ce que leurs conditions
  n'autorisent probablement pas.
- **Qualité et vitesse** : les modèles gratuits sont en général nettement moins bons que
  Claude pour du code complexe, et souvent lents (une à deux minutes par réponse
  n'est pas rare).
- **Conditions d'utilisation** : faire passer ton abonnement Claude par un routeur tiers
  peut ne pas respecter les conditions d'Anthropic. Vérifie-les avant de t'y fier.
- **Si OmniRoute est arrêté**, Claude Code ne répond plus. Relance le service, ou retire
  le bloc `env` de `~/.claude/settings.json`.
- **Sécurité** : n'expose pas les ports 3001 et 20128 sur Internet.

## Commandes utiles

| Action | Commande |
|---|---|
| Logs OmniRoute | `journalctl --user -u omniroute -f` |
| Logs FreeLLMAPI | `journalctl --user -u freellmapi -f` |
| Redémarrer | `systemctl --user restart omniroute freellmapi` |
| Tout arrêter | `systemctl --user disable --now omniroute freellmapi` |
| Mettre à jour FreeLLMAPI | `cd ~/scientific-ai/freellmapi && git pull && npm install && npm run build && systemctl --user restart freellmapi` |
| Mettre à jour OmniRoute | `npm install -g --ignore-scripts --include=optional omniroute && systemctl --user restart omniroute` |

## Dépannage

| Problème | Piste |
|---|---|
| `fish: Unknown command: omniroute` | Ouvre un nouveau terminal, ou `fish_add_path -U ~/.npm-global/bin` |
| `EACCES` pendant `npm install -g` | Configure le préfixe `~/.npm-global` (étape 1), sans `sudo` |
| Erreur 401 | Tu as mélangé la clé OmniRoute et la unified key de FreeLLMAPI |
| Service FreeLLMAPI qui redémarre en boucle | Un autre programme occupe le port 3001 (`ss -ltnp \| grep 3001`) |
| `jq: parse error` sur `settings.json` | Virgule oubliée, ou bloc `env` placé après la dernière `}` |
| Mot de passe FreeLLMAPI oublié | « Forgot password? » : le code s'affiche dans `journalctl --user -u freellmapi` |
