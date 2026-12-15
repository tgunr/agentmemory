---
type: Fact
title: # Set mini hermes default model to kilo subq-savant

source: hermes
session_id: 
description: # Set mini hermes default model to kilo subq-savant

source: hermes
session_id: 20261213_223328_ca00d5
resource: hermes://session/20261213_223328_ca00d5

# Conversation

- **Session ID:** `20261213_22
resource: agentmemory://memory/mem_mxn30c0l_a1bdde056017
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/Desktop"]
timestamp: 2026-12-15T11:25:40.718Z
source: agentmemory
strength: 7
---
# Content

# Set mini hermes default model to kilo subq-savant

source: hermes
session_id: 20261213_223328_ca00d5
resource: hermes://session/20261213_223328_ca00d5

# Conversation

- **Session ID:** `20261213_223328_ca00d5`
- **Source:** desktop
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-14T04:33:28Z
- **Messages:** 40
- **CWD:** `/Users/davec/Desktop`
- **Tokens:** 53671 in / 4517 out
- **Est. cost:** $0.0144

---

### 👤 User — 2026-12-14T04:33:28Z

set the mini hermes default model to kilo subq-savant

### 🤖 Assistant — 2026-12-14T04:33:34Z

**Tool call: terminal**

```json
{
  "command": "hostname; grep -n -A3 \"^model:\\|^provider:\" ~/.hermes/config.yaml | head -40"
}
```

**Tool call: terminal**

```json
{
  "command": "hermes models 2>/dev/null | grep -i \"subq\\|savant\" | head -20"
}
```

### 🤖 Assistant — 2026-12-14T04:33:39Z

**Tool call: terminal**

```json
{
  "command": "hermes models 2>&1 | head -60"
}
```

### 🤖 Assistant — 2026-12-14T04:33:45Z

**Tool call: terminal**

```json
{
  "command": "hermes model list 2>&1 | head -80"
}
```

### 🤖 Assistant — 2026-12-14T04:33:50Z

**Tool call: terminal**

```json
{
  "command": "hermes config --help 2>&1 | tail -30; echo ---; hermes model --help 2>&1 | tail -20"
}
```

**Tool call: terminal**

```json
{
  "command": "grep -rn \"subq\" ~/.hermes/config.yaml | head -30; echo ---; grep -n -B2 -A20 \"kilocode\" ~/.hermes/config.yaml | head -80"
}
```

### 🤖 Assistant — 2026-12-14T04:33:56Z

**Tool call: terminal**

```json
{
  "command": "sed -n 830,880p ~/.hermes/config.yaml"
}
```

**Tool call: terminal**

```json
{
  "command": "grep -rn -i \"savant\" ~/.hermes/*.json ~/.hermes/cache/*.json ~/.hermes/models* 2>/dev/null | head -20; echo ---; grep -n -A15 \"^kilocode:\" ~/.hermes/config.yaml | head -40"
}
```

### 🤖 Assistant — 2026-12-14T04:34:06Z

**Tool call: terminal**

```json
{
  "command": "ls -la ~/.hermes/profiles/ 2>/dev/null; echo ---; stat -f \"%Sm %N\" ~/.hermes/config.yaml; echo ---; hermes config get model.default; hermes config get model.provider"
}
```

**Tool call: terminal**

```json
{
  "command": "grep -rn \"model:\" ~/.hermes/profiles/*/config.yaml 2>/dev/null | head; echo ---; ls ~/.hermes/profiles 2>/dev/null"
}
```

### 🤖 Assistant — 2026-12-14T04:34:14Z

Already set on mini (Mini.local) — no change needed:

- `model.default: subquadratic/subq-savant-1.4`
- `model.provider: custom:kilocode` (base_url `https://api.kilo.ai/api/gateway`)

`hermes config get model.default` returns `subquadratic/subq-savant-1.4` and this session is already running on it. If you meant a different profile (ai, cc, designer, ollama, systems, worker each have their own config), say which and I'll set that one too.

### 👤 User — 2026-12-14T04:34:56Z

what is the pricing for this model?

### 🤖 Assistant — 2026-12-14T04:34:59Z

**Tool call: terminal**

```json
{
  "command": "python3 -c \"\nimport json\nd=json.load(open('/Users/davec/.hermes/models_dev_cache.json'))\nfor pid,p in d.items():\n    if 'subq' in pid.lower() or 'subquadratic' in str(p.get('name','')).lower():\n        for mid,m in p.get('models',{}).items():\n            if 'savant' in mid: print(pid, mid, m.get('cost'), m.get('limit'))\n\""
}
```

**Tool call: terminal**

```json
{
  "command": "curl -s -m 20 https://api.kilo.ai/api/gateway/v1/models -H \"Authorization: Bearer $(grep -h KILOCODE_API_KEY ~/.hermes/.env 2>/dev/null | cut -d= -f2- | tr -d '\\\"')\" | python3 -c \"\nimport json,sys\nd=json.load(sys.stdin)\nfor m in d.get('data',[]):\n    if 'savant' in m.get('id','').lower() or 'subq' in m.get('id','').lower():\n        print(json.dumps(m,indent=1)[:1200])\n\" 2>&1 | head -60"
}
```

### 🤖 Assistant — 2026-12-14T04:35:03Z

**subquadratic/subq-savant-1.4** (via Kilo gateway), confirmed against the live `/v1/models` listing:

| | per 1M tokens |
|---|---|
| Input | $0.10 |
| Output | $0.50 |
| Cache read | $0.01 |

Context/output limit 4,194,304 tokens. Two notes from the listing: it's not a free model, and `mayTrainOnYourPrompts: true` is flagged for it — worth knowing if you route sensitive work through it.

### 👤 User — 2026-12-14T04:36:
