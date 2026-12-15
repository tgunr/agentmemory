---
type: Fact
title: # Hermes and Odysseus AI Agent Comparison

source: hermes
session_id: 20260626_0
description: # Hermes and Odysseus AI Agent Comparison

source: hermes
session_id: 20260626_072957_381ad0
resource: hermes://session/20260626_072957_381ad0

# Conversation

- **Session ID:** `20260626_072957_381ad
resource: agentmemory://memory/mem_mxn2ai7n_beb7c80e74db
tags: ["okf", "okf-hermes", "hermes", "/Volumes/davec"]
timestamp: 2026-12-14T09:28:30.742Z
source: agentmemory
strength: 7
---
# Content

# Hermes and Odysseus AI Agent Comparison

source: hermes
session_id: 20260626_072957_381ad0
resource: hermes://session/20260626_072957_381ad0

# Conversation

- **Session ID:** `20260626_072957_381ad0`
- **Source:** tui
- **Model:** kilo-auto/balanced
- **Started:** 2026-06-26T12:29:59Z
- **Ended:** 2026-08-26T19:22:16Z
- **Messages:** 14
- **CWD:** `/Volumes/davec`
- **Tokens:** 36 in / 1999 out
- **Est. cost:** $0.0296

---

### 👤 User — 2026-06-26T12:29:59Z

Compare Hermes with https://github.com/pewdiepie-archdaemon/odysseus

### 🤖 Assistant — 2026-06-26T12:31:00Z

<details><summary>Reasoning</summary>

The user wants me to compare Hermes (the agent they're using) with a GitHub project called "odysseus". Let me fetch information about the GitHub project and compare it with what I know about Hermes.

Let me first load the hermes-agent skill to understand Hermes's features, and also extract content from the GitHub repo.

</details>

**Tool call: web_extract**

```json
{
  "urls": [
    "https://github.com/pewdiepie-archdaemon/odysseus"
  ]
}
```

**Tool call: skill_view**

```json
{
  "name": "hermes-agent"
}
```

### 🤖 Assistant — 2026-06-26T12:31:00Z

<details><summary>Reasoning</summary>

The user wants a comparison between Hermes and "Odysseus" at https://github.com/pewdiepie-archdaemon/odysseus. Let me search for what this project is, since the web extract failed due to Brave Search being search-only backend.

</details>

**Tool call: web_search**

```json
{
  "query": "pewdiepie-archdaemon odysseus github AI agent"
}
```

### 🤖 Assistant — 2026-06-26T12:31:00Z

<details><summary>Reasoning</summary>

So Odysseus is PewDiePie's project - a self-hosted AI workspace. Let me get more details about it from the README and the project page.

</details>

**Tool call: web_extract**

```json
{
  "urls": [
    "https://github.com/pewdiepie-archdaemon/odysseus/blob/main/README.md",
    "https://pewdiepie-archdaemon.github.io/odysseus/"
  ]
}
```

### 🤖 Assistant — 2026-06-26T12:31:00Z

<details><summary>Reasoning</summary>

Web extract is failing because Brave Search Free is search only. Let me try to get the raw README from GitHub or use the browser.

</details>

**Tool call: terminal**

```json
{
  "command": "curl -sL https://raw.githubusercontent.com/pewdiepie-archdaemon/odysseus/main/README.md | head -300",
  "timeout": 15
}
```

### 🤖 Assistant — 2026-06-26T12:31:00Z

<details><summary>Reasoning</summary>

Now let me get the setup guide for more technical details about Odysseus's architecture.

</details>

**Tool call: terminal**

```json
{
  "command": "curl -sL https://raw.githubusercontent.com/pewdiepie-archdaemon/odysseus/main/docs/setup.md | head -200",
  "timeout": 15
}
```

**Tool call: terminal**

```json
{
  "command": "curl -sL https://raw.githubusercontent.com/pewdiepie-archdaemon/odysseus/main/ROADMAP.md | head -150",
  "timeout": 15
}
```

### 🤖 Assistant — 2026-06-26T12:31:00Z

<details><summary>Reasoning</summary>

Now I have a good picture of both projects. Let me synthesize a comparison.Hermes (Nous Research) is an open-source AI agent framework focused on:
- CLI + messaging platforms (Telegram, Discord, Slack, etc.)
- Multi-provider, multi-model
- Self-improving via skills
- Persistent memory
- Profiles
- Cron jobs, webhooks, delegation
- MCP supportHermes is a comprehensive AI agent with many advanced features including MCP support, multi-agent delegation, cron scheduling, and extensive platform integrations. It has a mature architecture with 20+ tools and providers, session management, skills system, and multiple backend options (local/Docker/SSH/Modal).The user is asking about Hermes' current capabilities compared to Odysseus. Based on the skill, I can now provide a detailed comparison.Let me structure this comparison clearly:1. **Architecture & Access**:
   - Hermes: CLI-first with messaging gateway (Telegram, Discord, Slack, etc.)
   - Odysseus: Web UI-first (browser-based)

2. **Agent Capabilities**:
   - Hermes: More mature multi-agent system with delegation, orchestrator/leaf roles, kanban for multi-agent work queues
   - Odysseus: Has agen
