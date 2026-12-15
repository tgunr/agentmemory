---
type: Fact
title: # Can kilo access models provided by subq.ai?

source: hermes
session_id: local-
description: # Can kilo access models provided by subq.ai?

source: hermes
session_id: local-ad9a66dea868eed9510319c6fa54fcc2577022116e13bc5ebe6757ff9a64afe3
resource: hermes://session/local-ad9a66dea868eed9510319
resource: agentmemory://memory/mem_mx7cd41p_1e9cb79b7634
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes"]
timestamp: 2026-12-04T09:17:48.450Z
source: agentmemory
strength: 7
---
# Content

# Can kilo access models provided by subq.ai?

source: hermes
session_id: local-ad9a66dea868eed9510319c6fa54fcc2577022116e13bc5ebe6757ff9a64afe3
resource: hermes://session/local-ad9a66dea868eed9510319c6fa54fcc2577022116e13bc5ebe6757ff9a64afe3

# Conversation

- **Session ID:** `local-ad9a66dea868eed9510319c6fa54fcc2577022116e13bc5ebe6757ff9a64afe3`
- **Source:** local
- **Model:** kilo-auto/free
- **Started:** 2026-12-03T07:25:28Z
- **Messages:** 28
- **CWD:** `/Users/davec/.hermes`
- **Tokens:** 153450 in / 4120 out

---

### 👤 User — 2026-12-03T07:25:30Z

Can kilo access models provided by subq.ai?

### 🤖 Assistant — 2026-12-03T07:25:43Z

<details><summary>Reasoning</summary>

The user is asking if Kilo (a coding agent) can access models provided by subq.ai. This is a specific technical question about model providers and integrations. Let me check if there's a relevant skill or if I need to search for information.

Looking at the available skills, I see several that might be relevant:
- `kilocode` category skills including `agents-sdk`, `cloudflare`, etc.
- `mlops` category skills including `nous-free-models`, `openwarp-providers`
- `integrations` category skills including `api-access`, `model-access-delegation`

The question is about Kilo (which appears to be a coding agent/IDE) and subq.ai (a model provider). This seems like it could be related to the `kilocode` skills or `model-access-delegation` skill.

Let me first check if there's a specific skill about Kilo or model providers. I should search for relevant skills or use web search to find current information.

</details>

**Tool call: web_search**

```json
{
  "query": "kilo coding agent subq.ai model provider",
  "limit": 5
}
```

### 🤖 Assistant — 2026-12-03T07:25:49Z

<details><summary>Reasoning</summary>

The search results don't directly answer the question about subq.ai. Let me search more specifically for subq.ai and Kilo integration.

</details>

**Tool call: web_search**

```json
{
  "limit": 5,
  "query": "subq.ai models API Kilo code integration"
}
```

### 🤖 Assistant — 2026-12-03T07:25:56Z

<details><summary>Reasoning</summary>

The search results show that subq.ai provides OpenAI-compatible APIs (Chat Completions and Responses API). The documentation shows how to configure it for OpenCode and VS Code's chatLanguageModels.json. Now I need to check if Kilo (the coding agent) supports OpenAI-compatible providers. Let me search for Kilo's model provider configuration.

</details>

**Tool call: web_search**

```json
{
  "limit": 5,
  "query": "Kilo code OpenAI compatible provider configuration model"
}
```

### 🤖 Assistant — 2026-12-03T07:26:13Z

<details><summary>Reasoning</summary>

Based on my research, I now have a clear answer. Kilo Code supports OpenAI-compatible providers, and subq.ai provides OpenAI-compatible APIs (both Chat Completions and Responses API). The subq.ai documentation explicitly shows how to configure it for OpenCode and VS Code, and Kilo's documentation shows how to add any OpenAI-compatible provider.

Let me provide a concise, direct answer based on the evidence I found.

</details>

**Yes.** Kilo Code supports any OpenAI-compatible provider, and subq.ai exposes both Chat Completions (`/v1/chat/completions`) and Responses (`/v1/responses`) APIs that are OpenAI-compatible.

**How to add it in Kilo:**

1. Open Settings → Providers → Custom provider
2. Fill in:
   - **Provider ID:** `subq` (or any unique name)
   - **Display name:** `SubQ`
   - **Provider API:** `OpenAI Compatible`
   - **Base URL:** `https://api.subq.ai/v1`
   - **API key:** Your SubQ API key
   - **Models:** Click *Fetch models* (subq.ai exposes `/v1/models`) or add manually:
     - `subq-savant-latest` (4M context, early access — requires waitlist)
     - `subq-snap-1.2` (decision model, available to all accounts)

**Kilo config equivalent (`~/.config/kilo/kilo.jsonc`):**
```jsonc
{
  "$schema": "https://app.kilo.ai/config.json",
  "model": "subq/subq-savant-latest",
  "provider": {
    "subq": {
      "options": {
        "baseURL": "https://api.subq.ai/v1",
        "apiKey": "{env:S...KEY}"
      },
      "models": {
        "subq-savant-latest": {
          "name": "SubQ Savant",
          "tool_call": tr
