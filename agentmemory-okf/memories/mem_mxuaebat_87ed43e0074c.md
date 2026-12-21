---
type: Fact
title: # Remove all fallbacks

source: hermes
session_id: local-2d6a645cd3f3483338ff918
description: # Remove all fallbacks

source: hermes
session_id: local-2d6a645cd3f3483338ff9185e927b4eb987d941f4fee231ff762f8b22227cf04
resource: hermes://session/local-2d6a645cd3f3483338ff9185e927b4eb987d941f4fee2
resource: agentmemory://memory/mem_mxuaebat_87ed43e0074c
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/Desktop/telegram-warden"]
timestamp: 2026-12-19T10:41:14.932Z
source: agentmemory
strength: 7
---
# Content

# Remove all fallbacks

source: hermes
session_id: local-2d6a645cd3f3483338ff9185e927b4eb987d941f4fee231ff762f8b22227cf04
resource: hermes://session/local-2d6a645cd3f3483338ff9185e927b4eb987d941f4fee231ff762f8b22227cf04

# Conversation

- **Session ID:** `local-2d6a645cd3f3483338ff9185e927b4eb987d941f4fee231ff762f8b22227cf04`
- **Source:** tui
- **Model:** kilo-auto/efficient
- **Started:** 2026-10-31T09:46:54Z
- **Ended:** 2026-10-31T09:54:39Z
- **Messages:** 20
- **CWD:** `/Users/davec/Desktop/telegram-warden`
- **Tokens:** 30571 in / 1139 out
- **Est. cost:** $-22976.0000

---

### 👤 User — 2026-10-31T09:47:25Z

remove all the fallbacks

### 🤖 Assistant — 2026-10-31T09:47:34Z

<details><summary>Reasoning</summary>

The user says "remove all the fallbacks" in the repo /Users/davec/Desktop/telegram-warden. I need to look at the codebase first to understand what "fallbacks" means here.

Let me explore.

</details>

**Tool call: terminal**

```json
{
  "command": "cd /Users/davec/Desktop/telegram-warden && git status --short && git branch --show-current && ls -la"
}
```

**Tool call: search_files**

```json
{
  "limit": 100,
  "output_mode": "content",
  "path": "/Users/davec/Desktop/telegram-warden",
  "pattern": "fallback|Fallback|FALLBACK"
}
```

### 🤖 Assistant — 2026-10-31T09:47:39Z

<details><summary>Reasoning</summary>

Not a git repo. Let me look at the full structure and the relevant files.

</details>

**Tool call: terminal**

```json
{
  "command": "cd /Users/davec/Desktop/telegram-warden && find . -type f -not -path '*/.*' | sort && echo \"---\" && wc -l $(find . -name '*.py' -not -path '*/.*')"
}
```

**Tool call: read_file**

```json
{
  "path": "/Users/davec/Desktop/telegram-warden/warden/persona.py"
}
```

**Tool call: read_file**

```json
{
  "path": "/Users/davec/Desktop/telegram-warden/warden/engine.py"
}
```

### 🤖 Assistant — 2026-10-31T09:47:43Z

<details><summary>Reasoning</summary>

"Remove all the fallbacks" — ambiguous. It could mean:
1. Remove the canned FALLBACKS reply texts (so a failed LLM call yields... nothing? or escalate?)
2. Remove fallback paths in general in the code.

I need to understand how decisions work. Let's read policy.py, models.py, tests, README, cli.py.

This is a moderately ambiguous request with real design consequences. Removing the fallback means when LLM fails, what happens? Options: escalate to human, or skip reply. I should look at the code first, then decide/ask.

Let me read the rest.

</details>

**Tool call: read_file**

```json
{
  "path": "/Users/davec/Desktop/telegram-warden/warden/policy.py"
}
```

**Tool call: read_file**

```json
{
  "path": "/Users/davec/Desktop/telegram-warden/warden/models.py"
}
```

**Tool call: read_file**

```json
{
  "path": "/Users/davec/Desktop/telegram-warden/tests/test_engine.py"
}
```

**Tool call: read_file**

```json
{
  "path": "/Users/davec/Desktop/telegram-warden/tests/test_persona.py"
}
```

**Tool call: read_file**

```json
{
  "path": "/Users/davec/Desktop/telegram-warden/tests/test_persona_more.py"
}
```

### 🤖 Assistant — 2026-10-31T09:47:48Z

<details><summary>Reasoning</summary>

Now let's read README, cli.py, adapters/console.py, adapters/business.py to see where fallbacks are used beyond persona. Also kilo.py.

The user request "remove all the fallbacks" — most likely referring to the canned persona FALLBACKS replies. The design consequence: when the LLM is unavailable or sanitize rejects the text, what happens? Options:
- escalate (notify owner) — safest, keeps the "no canned reply ever sent" property.
- return None and let the decision be skipped/ignored.

Given it's a scam-screening bot that stalls bots, removing fallbacks means: if drafting fails, don't send anything (or escalate). Let me check the adapters to see how reply_text=None is handled.

Let me read the rest of the files.

</details>

**Tool call: read_file**

```json
{
  "path": "/Users/davec/Desktop/telegram-warden/README.md"
}
```

**Tool call: read_file**

```json
{
  "path": "/Users/davec/Desktop/telegram-warden/warden/cli.py"
}
```

**Tool call: read_file**

```json
{
  "path": "/Users/davec/Desktop/telegram-warden/warden/adapters/console.py"
}
```

**Tool call: read_fi
