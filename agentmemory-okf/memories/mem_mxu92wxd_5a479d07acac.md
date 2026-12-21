---
type: Fact
title: # Kilo gateway URL for OpenAI-compatible access

source: hermes
session_id: 6236
description: # Kilo gateway URL for OpenAI-compatible access

source: hermes
session_id: 62367f0e3b33
resource: hermes://session/62367f0e3b33

# Conversation

- **Session ID:** `62367f0e3b33`
- **Source:** webui
-
resource: agentmemory://memory/mem_mxu92wxd_5a479d07acac
tags: ["okf", "okf-hermes", "hermes", "hermes://session/62367f0e3b33"]
timestamp: 2026-12-19T10:04:23.676Z
source: agentmemory
strength: 7
---
# Content

# Kilo gateway URL for OpenAI-compatible access

source: hermes
session_id: 62367f0e3b33
resource: hermes://session/62367f0e3b33

# Conversation

- **Session ID:** `62367f0e3b33`
- **Source:** webui
- **Model:** kilo-auto/balanced
- **Started:** 2026-06-26T09:58:48Z
- **Messages:** 4
- **Tokens:** 12 in / 155 out
- **Est. cost:** $0.0184

---

### 👤 User — 2026-06-26T09:58:49Z

What is the Kilo gateway URL for open AI compatible access?

### 🤖 Assistant — 2026-06-26T09:59:01Z

<details><summary>Reasoning</summary>

The user is asking about the Kilo gateway URL for OpenAI-compatible access. Let me search for this information.

</details>

**Tool call: web_search**

```json
{
  "query": "Kilo AI gateway OpenAI compatible API URL endpoint"
}
```

### 🤖 Assistant — 2026-06-26T09:59:01Z

<details><summary>Reasoning</summary>

I have the information needed.

</details>

The Kilo AI Gateway's OpenAI-compatible base URL is:

```
https://api.kilo.ai/api/gateway
```

You'll need an API key from [app.kilo.ai](https://app.kilo.ai) — sign in, navigate to **API Keys**, and generate one. Then point any OpenAI-compatible SDK at that base URL with the key as your Bearer token.
