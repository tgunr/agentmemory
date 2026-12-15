---
type: Fact
title: # Difference Between /todo and AgentMemory Action

source: hermes
session_id: 20
description: # Difference Between /todo and AgentMemory Action

source: hermes
session_id: 20260723_164525_968008
resource: hermes://session/20260723_164525_968008

# Conversation

- **Session ID:** `20260723_1645
resource: agentmemory://memory/mem_mxn2dbf7_cc58202006b1
tags: ["okf", "okf-hermes", "hermes", "/Volumes/AI/agentmemory"]
timestamp: 2026-12-14T09:32:54.921Z
source: agentmemory
strength: 7
---
# Content

# Difference Between /todo and AgentMemory Action

source: hermes
session_id: 20260723_164525_968008
resource: hermes://session/20260723_164525_968008

# Conversation

- **Session ID:** `20260723_164525_968008`
- **Source:** tui
- **Model:** kilo-auto/free
- **Started:** 2026-07-23T21:45:26Z
- **Ended:** 2026-08-26T19:22:16Z
- **Messages:** 118
- **CWD:** `/Volumes/AI/agentmemory`
- **Tokens:** 307979 in / 22114 out

---

### 👤 User — 2026-07-23T21:45:26Z

what is the difference between /todo and agentmemory action?

### 🤖 Assistant — 2026-07-23T21:45:33Z

<details><summary>Reasoning</summary>

The user is asking about the difference between `/todo` (which is the `todo` tool I have) and "agentmemory action" (likely a todo/list task system within the agentmemory project itself). Let me look at the agentmemory codebase to understand what "action" means in that context.

</details>

**Tool call: search_files**

```json
{
  "output_mode": "files_only",
  "path": "/Volumes/AI/agentmemory",
  "pattern": "todo|to-do|task"
}
```

**Tool call: search_files**

```json
{
  "output_mode": "files_only",
  "path": "/Volumes/AI/agentmemory",
  "pattern": "action.*todo|todo.*action"
}
```

### 🤖 Assistant — 2026-07-23T21:45:40Z

<details><summary>Reasoning</summary>

The search results are too broad. I need to narrow down to find the actual implementation of both `/todo` and the "agentmemory action" concept. The user is asking about two things in the agentmemory repo:

1. A `/todo` concept
2. An "agentmemory action" concept

Let me search more specifically. Maybe these are MCP tools or REST endpoints. Let me search for "todo" in the actual source code (src/), and also search for "action" in the types/functions to understand what an "action" is in agentmemory.

</details>

**Tool call: search_files**

```json
{
  "context": 3,
  "limit": 30,
  "path": "/Volumes/AI/agentmemory/src",
  "pattern": "\\btodo\\b"
}
```

**Tool call: search_files**

```json
{
  "context": 3,
  "limit": 30,
  "path": "/Volumes/AI/agentmemory/src",
  "pattern": "\\baction\\b"
}
```

### 🤖 Assistant — 2026-07-23T21:45:46Z

<details><summary>Reasoning</summary>

The search results aren’t giving me a clear repo-local concept called “agentmemory action” yet. I need to narrow this to actual feature names instead of broad keyword matches. The most likely place is the MCP/CLI surface or a knowledge-base file like the ROADMAP/README. I’ll inspect those directly because generic keyword search is returning too much unrelated `action`/`todo` noise.

</details>

**Tool call: read_file**

```json
{
  "limit": 220,
  "offset": 1,
  "path": "/Volumes/AI/agentmemory/README.md"
}
```

**Tool call: read_file**

```json
{
  "limit": 240,
  "offset": 1,
  "path": "/Volumes/AI/agentmemory/ROADMAP.md"
}
```

**Tool call: search_files**

```json
{
  "context": 3,
  "limit": 30,
  "path": "/Volumes/AI/agentmemory/src",
  "pattern": "agentmemory.*action|action.*agentmemory|\"action\"|function_id: \"action|mcp::action|api::action"
}
```

### 🤖 Assistant — 2026-07-23T21:45:53Z

<details><summary>Reasoning</summary>

The user is asking about the difference between `/todo` and agentmemory action. But wait — this question seems to be about Hermes Agent's `/todo` feature, not agentmemory's "action" feature. The user is asking about Hermes Agent, which has both `todo` tool and could conceptually relate to "agentmemory action". Let me search more carefully.

Actually, looking at the context more carefully: the user might be asking about:
1. Hermes Agent's `/todo` tool
2. agentmemory's "action" system

OR they might be asking about something within Hermes Agent itself. Let me search for "todo" in Hermes Agent.

</details>

**Tool call: search_files**

```json
{
  "context": 2,
  "limit": 30,
  "path": "/Volumes/AI/agentmemory",
  "pattern": "/todo"
}
```

### 🤖 Assistant — 2026-07-23T21:46:01Z

<details><summary>Reasoning</summary>

Based on my search results, I can see the difference between `/todo` and agentmemory's "action" concept. Let me provide a clear answer:

1. **`/todo`** - This appears to be a path/file reference from the Hermes-agent codeb
