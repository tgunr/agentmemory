---
type: Fact
title: # What are the pricings for Subq.ai models?

source: hermes
session_id: local-c1
description: # What are the pricings for Subq.ai models?

source: hermes
session_id: local-c1e8f50e29a1782d84f0d771d543bfd57c12c247955159819c2c073954b0117c
resource: hermes://session/local-c1e8f50e29a1782d84f0d771
resource: agentmemory://memory/mem_mx8rt8hw_c041249ec187
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes"]
timestamp: 2026-12-04T09:17:50.006Z
source: agentmemory
strength: 7
---
# Content

# What are the pricings for Subq.ai models?

source: hermes
session_id: local-c1e8f50e29a1782d84f0d771d543bfd57c12c247955159819c2c073954b0117c
resource: hermes://session/local-c1e8f50e29a1782d84f0d771d543bfd57c12c247955159819c2c073954b0117c

# Conversation

- **Session ID:** `local-c1e8f50e29a1782d84f0d771d543bfd57c12c247955159819c2c073954b0117c`
- **Source:** local
- **Model:** subq-savant-latest
- **Started:** 2026-12-03T07:44:34Z
- **Ended:** 2026-12-03T18:23:27Z
- **Messages:** 25
- **CWD:** `/Users/davec/.hermes`
- **Tokens:** 39021 in / 4777 out

---

### 👤 User — 2026-12-03T07:44:35Z

What are the pricings for Subq.ai models?

### 🤖 Assistant — 2026-12-03T07:44:39Z

<details><summary>Reasoning</summary>

rt1.0.VIk9mT1fqdtsmx7ljN+knnrlGHJNxfzPumFU3+VagZvseOfVIdFO28rOhGODw+cNjKfgrvAhD8q2oGq+4oJSci7Qczo2lu1Fyo7TeepF6EXPzyR6gc6MZmCatWimgsXjyF9Bto0MdpensSen0QTxjBZa7bDJclk3aKlYg92uKjP8+zWGoklnb4DPGoyzVNcNpeq1tA==

</details>

**Tool call: web_search**

```json
{
  "query": "Subq.ai API pricing models",
  "limit": 5
}
```

**Tool call: web_extract**

```json
{
  "urls": [
    "https://subq.ai/pricing"
  ]
}
```

### 🤖 Assistant — 2026-12-03T07:44:42Z

<details><summary>Reasoning</summary>

rt1.0.m3XwMX5SR1e9ahaCIx/9SYgeHYz6IA7ZrAaXs6OO5anGoNkke5nlM6tdwTlYI2HIabJoop0+0It8WzddK1csXBzY4lETX0ZrWy5VCxOIA6g+zl5E+/g3HaB3CLAjPHmG6zhs/l5zymyOHli5NPtP

</details>

Current pricing (per docs.subq.ai):

**SubQ Savant 1.4** (`subq-savant-1.4` / `subq-savant-latest`) — long-context reasoning model, 4M context window, early access:
- Input: **$0.10 / 1M tokens**
- Cached input: **$0.01 / 1M tokens**
- Output: **$0.50 / 1M tokens** (reasoning tokens bill as output)

Rates are the same at any prompt length. Example from the docs: reading a 1M-token contract set and returning 2,000 output tokens costs about $0.10.

**SubQ Snap 1.2** (`subq-snap-1.2` / `subq-snap-latest`) — decision model on the Decisions API:
- Input: **$0.04 / 1M tokens**
- Output: **free**

New users get 100M free tokens. For reference, I'm running as `subq-savant-latest` right now.

### 👤 User — 2026-12-03T07:45:32Z

Show me some examples of using SubQ Snap

### 🤖 Assistant — 2026-12-03T07:45:39Z

<details><summary>Reasoning</summary>

rt1.0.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
