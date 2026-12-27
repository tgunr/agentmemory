---
type: Fact
title: # Locate HERMES_API_KEY

source: hermes
session_id: local-56fc49491b80de7eb7c7a3
description: # Locate HERMES_API_KEY

source: hermes
session_id: local-56fc49491b80de7eb7c7a3ab006677348898469581e4ea9749fa9aeb6df59d71
resource: hermes://session/local-56fc49491b80de7eb7c7a3ab006677348898469581e4
resource: agentmemory://memory/mem_mxzx8yw6_615e7ca8a9fe
tags: ["okf", "okf-hermes", "hermes", "/home/davec"]
timestamp: 2026-12-23T09:19:47.228Z
source: agentmemory
strength: 7
---
# Content

# Locate HERMES_API_KEY

source: hermes
session_id: local-56fc49491b80de7eb7c7a3ab006677348898469581e4ea9749fa9aeb6df59d71
resource: hermes://session/local-56fc49491b80de7eb7c7a3ab006677348898469581e4ea9749fa9aeb6df59d71

# Conversation

- **Session ID:** `local-56fc49491b80de7eb7c7a3ab006677348898469581e4ea9749fa9aeb6df59d71`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-22T09:01:07Z
- **Ended:** 2026-12-22T14:50:35Z
- **Messages:** 14
- **CWD:** `/home/davec`
- **Tokens:** 32477 in / 1821 out
- **Est. cost:** $0.0033

---

### 👤 User — 2026-12-22T09:10:42Z

how do i find the HERMES_API_KEY?

### 🤖 Assistant — 2026-12-22T09:11:04Z

**Tool call: execute_code**

```json
{
  "code": "from hermes_tools import terminal, search_files\n\nprint(terminal(\"env | grep -i hermes_api | sed 's/=.*/=<set>/'\")[\"output\"])\nprint(terminal(\"ls -la ~/.hermes/ 2>/dev/null | head -40\")[\"output\"])\nprint(search_files(pattern=\"HERMES_API_KEY\", target=\"content\", path=\"/home/davec/.hermes\", limit=20))\n"
}
```

### 🤖 Assistant — 2026-12-22T09:12:18Z

**Tool call: execute_code**

```json
{
  "code": "from hermes_tools import terminal\n\nprint(terminal(\"ls -la ~/.hermes/.env* ~/.hermes/*.env 2>/dev/null; grep -l 'HERMES_API_KEY' ~/.hermes/.env ~/.hermes/config.yaml 2>/dev/null\")[\"output\"])\nprint(terminal(\"grep -n 'api_key\\\\|API_KEY' ~/.hermes/.env 2>/dev/null | sed -E 's/(=.{6}).*/\\\\1…/'\")[\"output\"])\nprint(terminal(\"python3 -c \\\"import json;d=json.load(open('/home/davec/.hermes/auth.json'));print(list(d.keys())[:40])\\\"\")[\"output\"])\nprint(terminal(\"which hermes && hermes --help 2>&1 | grep -i -A2 'key\\\\|auth' | head -40\")[\"output\"])\n"
}
```

### 🤖 Assistant — 2026-12-22T09:12:33Z

**Tool call: execute_code**

```json
{
  "code": "from hermes_tools import terminal\n\nprint(terminal(\"grep -rn 'HERMES_API_KEY' ~/.hermes/.env ~/.hermes/config.yaml ~/.hermes/auth.json 2>/dev/null | cut -c1-200\")[\"output\"] or \"(no HERMES_API_KEY in .env/config.yaml/auth.json)\")\nprint(terminal(\"grep -rln 'HERMES_API_KEY' ~/.hermes/hermes-agent --include='*.py' 2>/dev/null | head -10\")[\"output\"])\nprint(terminal(\"grep -rn 'HERMES_API_KEY' ~/.hermes/hermes-agent/hermes/*.py ~/.hermes/hermes-agent/hermes/**/*.py 2>/dev/null | head -10\")[\"output\"])\n"
}
```

### 🤖 Assistant — 2026-12-22T09:12:48Z

**Tool call: execute_code**

```json
{
  "code": "from hermes_tools import terminal, search_files\n\nprint(terminal(\"grep -rn 'HERMES_API_KEY' ~/.hermes/hermes-agent/tui_gateway/methods_tools.py ~/.hermes/hermes-agent/hermes_cli/*.py 2>/dev/null | head -20\")[\"output\"])\nprint(terminal(\"grep -rn 'HERMES_API_KEY' ~/.hermes/hermes-agent --include='*.md' --include='*.yaml' --include='*.sh' --include='*.toml' 2>/dev/null | head -20\")[\"output\"])\n"
}
```

### 🤖 Assistant — 2026-12-22T09:13:14Z

**Tool call: execute_code**

```json
{
  "code": "from hermes_tools import read_file\n\nr = read_file(\"/home/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py\", offset=1225, limit=55)\nprint(r[\"text\"])\n"
}
```

### 🤖 Assistant — 2026-12-22T09:13:27Z

**Tool call: execute_code**

```json
{
  "code": "from hermes_tools import terminal\n\nprint(terminal(\"grep -n -i 'api_key\\\\|base_url\\\\|subq\\\\|subquadratic' ~/.hermes/config.yaml | sed -E 's/(sk-|s2_|[A-Za-z0-9]{24,})/<redacted>/g' | head -40\")[\"output\"])\nprint(terminal(\"grep -n 'SUBQ\\\\|HERMES_BASE_URL\\\\|HERMES_API' ~/.hermes/.env | sed -E 's/=(.{6}).*/=\\\\1…/'\")[\"output\"])\n"
}
```

### 🤖 Assistant — 2026-12-22T09:13:44Z

Short answer: on this machine it isn't set at all — but here's where it lives and how you'd find it.

**Where Hermes looks for it** (first hit wins):
1. Environment variable `HERMES_API_KEY`
2. `~/.hermes/.env` (alongside `HERMES_BASE_URL`)
3. `config.yaml` → provider block `api_key:` (currently `''` everywhere in your `~/.hermes/config.yaml`)

**How to check:**
```bash
grep -n 'HERMES_API_KEY\|HERMES_BASE_URL' ~/.hermes/.env
grep -n 'api_key' ~/.hermes/config.yaml
```
or in the TUI, the status/config panel shows it masked as `****1234` (it's rendered from `get_secret("HERMES_API_KEY") or cfg["api_key"]`).

**Your current 
