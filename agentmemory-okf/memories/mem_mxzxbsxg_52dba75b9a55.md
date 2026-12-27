---
type: Fact
title: # Add YouTube credentials for tasks

source: hermes
session_id: local-f9d213565e
description: # Add YouTube credentials for tasks

source: hermes
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
resource: hermes://session/local-f9d213565e4d34fdedf9f29dcd35d420
resource: agentmemory://memory/mem_mxzxbsxg_52dba75b9a55
tags: ["okf", "okf-hermes", "hermes", "/home/davec"]
timestamp: 2026-12-23T09:21:59.833Z
source: agentmemory
strength: 7
---
# Content

# Add YouTube credentials for tasks

source: hermes
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
resource: hermes://session/local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a

# Conversation

- **Session ID:** `local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.5
- **Started:** 2026-12-22T11:16:44Z
- **Ended:** 2026-12-22T14:50:36Z
- **Messages:** 448
- **CWD:** `/home/davec`
- **Tokens:** 541183 in / 44253 out
- **Est. cost:** $0.1170

---

### 👤 User — 2026-12-22T11:16:51Z

How do I add my credentials for youtube so tasks can use them?

### 👤 User — 2026-12-22T11:16:51Z

How do I add my credentials for youtube so tasks can use them?

### 🤖 Assistant — 2026-12-22T11:17:09Z

**Tool call: skill_view**

```json
{
  "name": "hermes-agent"
}
```

**Tool call: skills_list**

```json
{
  "category": "integration"
}
```

### 🤖 Assistant — 2026-12-22T11:17:09Z

**Tool call: skill_view**

```json
{
  "name": "hermes-agent"
}
```

**Tool call: skills_list**

```json
{
  "category": "integration"
}
```

### 🤖 Assistant — 2026-12-22T11:17:19Z

**Tool call: execute_code**

```json
{
  "code": "from hermes_tools import terminal, search_files\nr = terminal(\"ls ~/.hermes/ && echo '---' && grep -o '^[A-Z0-9_]*' ~/.hermes/.env 2>/dev/null | sort\", timeout=30)\nprint(r[\"output\"])\nr2 = terminal(\"grep -rin youtube ~/.hermes/config.yaml ~/.hermes/.env 2>/dev/null | sed 's/=.*/=<redacted>/' | head -40\", timeout=30)\nprint(r2[\"output\"])\nr3 = terminal(\"ls ~/.hermes/skills | head -80\", timeout=30)\nprint(r3[\"output\"])"
}
```

**Tool call: tool_search**

```json
{
  "queries": [
    "youtube",
    "youtube transcript video captions",
    "google oauth youtube"
  ]
}
```

### 🤖 Assistant — 2026-12-22T11:17:37Z

**Tool call: execute_code**

```json
{
  "code": "from hermes_tools import terminal\nr = terminal(\"sed -n '1085,1125p' ~/.hermes/config.yaml\", timeout=30)\nprint(r[\"output\"])\nr2 = terminal(\"find ~/.hermes/skills -maxdepth 3 -iname '*youtube*' 2>/dev/null; echo ---; grep -ril youtube ~/.hermes/skills --include=SKILL.md | head -20\", timeout=60)\nprint(r2[\"output\"])\nr3 = terminal(\"ls ~/.hermes/skills/social-media/ ~/.hermes/skills/media/ 2>/dev/null\", timeout=30)\nprint(r3[\"output\"])"
}
```

### 🤖 Assistant — 2026-12-22T11:17:47Z

**Tool call: execute_code**

```json
{
  "code": "from hermes_tools import terminal\nr = terminal(\"find ~/.hermes ~/ -maxdepth 5 -iname '*youtube-content*' -not -path '*/.cache/*' 2>/dev/null | head; echo ---; grep -rl 'youtube-content' ~/.hermes/skills ~/.hermes/shared-skills 2>/dev/null | head\", timeout=120)\nprint(r[\"output\"])\nr2 = terminal(\"grep -rin 'youtube' ~/.hermes/skills --include='*.md' | head -30\", timeout=60)\nprint(r2[\"output\"])"
}
```

### 🤖 Assistant — 2026-12-22T11:18:05Z

**Tool call: execute_code**

```json
{
  "code": "from hermes_tools import terminal\ncmds = [\n \"ls -la ~/.hermes/credentials ~/.hermes/secrets ~/.hermes/vault 2>/dev/null\",\n \"grep -rin 'google\\\\|youtube' ~/.hermes/config.yaml | head -50\",\n \"ls ~/.config 2>/dev/null | head -50; echo ---; ls ~/.config/gws 2>/dev/null; ls ~/.gws ~/.google 2>/dev/null\",\n \"python3 -c \\\"import json;d=json.load(open('/home/davec/.hermes/auth.json'));print(list(d.keys()))\\\" 2>/dev/null\",\n]\nfor c in cmds:\n    r = terminal(c, timeout=30)\n    print(\"$\", c)\n    print(r[\"output\"])"
}
```

### 🤖 Assistant — 2026-12-22T11:18:16Z

**Tool call: execute_code**

```json
{
  "code": "from hermes_tools import terminal, search_files\nr = search_files(pattern=\"google_accounts\", path=\"/home/davec/.hermes/hermes-agent\", target=\"content\", limit=40)\nfor m in r.get(\"matches\", [])[:40]:\n    print(m[\"path\"], m[\"line\"], m[\"content\"][:160])\nprint(\"=====\")\nr2 = terminal(\"ls ~/.hermes/hermes-agent | head -50\", timeout=30)\nprint(r2[\"output\"])"
}
```

### 🤖 Assistant — 2026-12-22T11:18:27Z

**Tool call: execute_code**

```json
{
  "code": "from hermes_tools import terminal\nfor c in [\n \"cat ~/.hermes/secrets/README.md\",\n \"grep -rl 'google_accounts' ~/.hermes/hermes-agent --include='*.py' 2>/
