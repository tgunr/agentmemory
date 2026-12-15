---
type: Fact
title: # Checking the current working directory

source: hermes
session_id: 20260705_09
description: # Checking the current working directory

source: hermes
session_id: 20260705_091656_434e21
resource: hermes://session/20260705_091656_434e21

# Conversation

- **Session ID:** `20260705_091656_434e21
resource: agentmemory://memory/mem_mxn2ng3i_c7e4d8a9443e
tags: ["okf", "okf-hermes", "hermes", "/Users/davec"]
timestamp: 2026-12-14T09:29:58.730Z
source: agentmemory
strength: 7
---
# Content

# Checking the current working directory

source: hermes
session_id: 20260705_091656_434e21
resource: hermes://session/20260705_091656_434e21

# Conversation

- **Session ID:** `20260705_091656_434e21`
- **Source:** tui
- **Model:** kilo-auto/efficient
- **Started:** 2026-07-05T14:16:56Z
- **Ended:** 2026-07-05T14:17:54Z
- **Messages:** 2
- **CWD:** `/Users/davec`
- **Tokens:** 6 in / 84 out
- **Est. cost:** $0.0086

---

### 👤 User — 2026-07-05T14:16:57Z

pwd

### 🤖 Assistant — 2026-07-05T14:17:03Z

<details><summary>Reasoning</summary>

The user is asking about the present working directory. I can answer this from my runtime context — I know the current working directory is `/Users/davec`. But I should also run the command to show real output.

</details>

The current working directory is:

```
/Users/davec
```

This is set in the runtime configuration and is the default starting point for all terminal commands in this session.
