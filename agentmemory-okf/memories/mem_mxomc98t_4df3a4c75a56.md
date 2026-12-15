---
type: Fact
title: # Remove Telegram bot token

source: hermes
session_id: local-d7f429802c02c57343
description: # Remove Telegram bot token

source: hermes
session_id: local-d7f429802c02c573437c7ecea159602422907f636f0fe312cf5f6c41df54f18b
resource: hermes://session/local-d7f429802c02c573437c7ecea159602422907f63
resource: agentmemory://memory/mem_mxomc98t_4df3a4c75a56
tags: ["okf", "okf-hermes", "hermes", "/Users/davec"]
timestamp: 2026-12-15T11:28:57.263Z
source: agentmemory
strength: 7
---
# Content

# Remove Telegram bot token

source: hermes
session_id: local-d7f429802c02c573437c7ecea159602422907f636f0fe312cf5f6c41df54f18b
resource: hermes://session/local-d7f429802c02c573437c7ecea159602422907f636f0fe312cf5f6c41df54f18b

# Conversation

- **Session ID:** `local-d7f429802c02c573437c7ecea159602422907f636f0fe312cf5f6c41df54f18b`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-14T16:28:48Z
- **Ended:** 2026-12-14T17:14:12Z
- **Messages:** 53
- **CWD:** `/Users/davec`
- **Tokens:** 38941 in / 8984 out
- **Est. cost:** $0.0153

---

### 👤 User — 2026-12-14T16:28:59Z

Remove the Telegram bot token from everything. I'm not going to use Telegram.

### 🤖 Assistant — 2026-12-14T16:29:10Z

**Tool call: terminal**

```json
{
  "command": "grep -rIl --exclude-dir=node_modules --exclude-dir=.git -iE 'telegram' ~/.hermes/config.yaml ~/.hermes/profiles/*/config.yaml ~/.hermes/.env ~/.env ~/.zshrc ~/.zprofile ~/.bashrc ~/.bash_profile ~/.config 2>/dev/null | head -50"
}
```

**Tool call: terminal**

```json
{
  "command": "ls ~/.hermes/ | head -40; echo ---; grep -n -iE 'telegram' -A6 ~/.hermes/config.yaml 2>/dev/null | sed -E 's/(token[\":= ]+)[A-Za-z0-9:_-]{8,}/\\1<REDACTED>/I'"
}
```

### 🤖 Assistant — 2026-12-14T16:29:21Z

**Tool call: terminal**

```json
{
  "command": "grep -n -iE 'telegram' ~/.hermes/.env | sed -E 's/=([A-Za-z0-9:_-]{6})[A-Za-z0-9:_-]+/=\\1…<REDACTED>/'; echo '--- systems profile ---'; grep -n -iE 'telegram' -A4 ~/.hermes/profiles/systems/config.yaml | sed -E 's/(token[\":= ]+)[^ ]{8,}/\\1<REDACTED>/I'; echo '--- gateway block ---'; sed -n '1175,1195p' ~/.hermes/config.yaml"
}
```

**Tool call: terminal**

```json
{
  "command": "security find-generic-password -s telegram 2>&1 | head -3; security dump-keychain ~/Library/Keychains/login.keychain-db 2>/dev/null | grep -iE '\"svce\".*telegram|\"acct\".*telegram' | head; echo '--- env ---'; env | grep -i telegram | sed -E 's/=.*/=<REDACTED>/'"
}
```

### 🤖 Assistant — 2026-12-14T16:29:29Z

**Tool call: terminal**

```json
{
  "command": "grep -rIn --exclude-dir=node_modules --exclude-dir=.git --exclude-dir=models --exclude-dir=browser-profile -E '[0-9]{8,10}:AA[A-Za-z0-9_-]{30,}' ~/.hermes ~/.config ~/.zshrc ~/.zprofile ~/.bashrc ~/.bash_profile ~/.startup 2>/dev/null | sed -E 's/([0-9]{4})[0-9]+:AA[A-Za-z0-9_-]+/\\1…:AA<REDACTED>/' | head -30"
}
```

**Tool call: terminal**

```json
{
  "command": "grep -rIn --exclude-dir=node_modules --exclude-dir=.git 'TELEGRAM_REACTIONS\\|TELEGRAM_ALLOWED_CHATS' ~/.zshrc ~/.zprofile ~/.zshenv ~/.bashrc ~/.bash_profile ~/.startup ~/.hermes/.env ~/.hermes/config.yaml 2>/dev/null | sed -E 's/=.*/=<REDACTED>/' | head -20; echo '--- bot_relay ---'; ls -la ~/.hermes/bot_relay 2>/dev/null | head"
}
```

### 👤 User — 2026-12-14T16:30:19Z

Remove the Telegram bot token from everything. I'm not going to use Telegram. This is pertaining to Hermes, in ~/.hermes

### 🤖 Assistant — 2026-12-14T16:30:25Z

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes && grep -rIl --exclude-dir=node_modules --exclude-dir=.git --exclude-dir=models --exclude-dir=browser-profile --exclude-dir=cache --exclude-dir=_retired --exclude-dir=backups -E '[0-9]{8,10}:AA[A-Za-z0-9_-]{30,}|TELEGRAM_BOT_TOKEN' . 2>/dev/null | head -30"
}
```

**Tool call: terminal**

```json
{
  "command": "grep -n 'TELEGRAM' ~/.hermes/.env | sed -E 's/=(.{4}).*/=\\1…<REDACTED>/'"
}
```

### 🤖 Assistant — 2026-12-14T16:32:55Z

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes && for f in pastes/paste_1_115935.txt .env.bak-20261125T155850Z .env.bak-20260930T103115Z .env.bak-20261023T122922Z config.yaml auth.json channel_directory.json bot_relay/*; do [ -f \"$f\" ] || continue; n=$(grep -cE '[0-9]{8,10}:AA[A-Za-z0-9_-]{30,}|TELEGRAM_BOT_TOKEN[=:] *[^ #]' \"$f\" 2>/dev/null); echo \"$n  $f\"; done"
}
```

**Tool call: terminal**

```json
{
  "command": "cd ~/.hermes && grep -rIl --exclude-dir=installs --exclude-dir=_retired --exclude-dir=browser-profile --exclude-dir=cache --exclude-dir=models -E '[0-9]{8,10}:AA[A-Za-z0-9_-]{30,}' . 2>/dev/null | head -20"
}
```

### 🤖 Assistant — 2026-12-14T16:35:36Z

**Tool call: terminal**

```json
{
  "command": "cd ~/.h
