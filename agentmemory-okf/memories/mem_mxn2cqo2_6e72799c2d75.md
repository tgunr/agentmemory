---
type: Fact
title: # AgentMemory titles from Hermes or Kilo Code

source: hermes
session_id: 202607
description: # AgentMemory titles from Hermes or Kilo Code

source: hermes
session_id: 20260717_073438_d106c8
resource: hermes://session/20260717_073438_d106c8

# Conversation

- **Session ID:** `20260717_073438_d
resource: agentmemory://memory/mem_mxn2cqo2_6e72799c2d75
tags: ["okf", "okf-hermes", "hermes", "/Volumes/AI/agentmemory"]
timestamp: 2026-12-14T09:31:52.180Z
source: agentmemory
strength: 7
---
# Content

# AgentMemory titles from Hermes or Kilo Code

source: hermes
session_id: 20260717_073438_d106c8
resource: hermes://session/20260717_073438_d106c8

# Conversation

- **Session ID:** `20260717_073438_d106c8`
- **Source:** tui
- **Model:** tencent/hy3:free
- **Started:** 2026-07-17T12:34:39Z
- **Ended:** 2026-08-26T19:22:16Z
- **Messages:** 310
- **CWD:** `/Volumes/AI/agentmemory`
- **Tokens:** 188764 in / 64611 out

---

### 👤 User — 2026-07-17T12:34:39Z

I am noticing that the AgentMemory session titles are generic. They should be using the title of the Hermes session or the Kilo Code session when possible. Only revert to generic if that's not possible.

### 🤖 Assistant — 2026-07-17T12:34:45Z

<details><summary>Reasoning</summary>

Let me understand the task. The user wants AgentMemory session titles to use the title of the Hermes session or the Kilo Code session when possible, instead of generic titles. Only revert to generic if not possible.

Let me explore the codebase to understand how session titles are currently generated. Let me start by searching for relevant code about titles, sessions, etc.

Let me look at the project structure and find where session titles are generated

</details>

**Tool call: search_files**

```json
{
  "pattern": "title",
  "path": "/Volumes/AI/agentmemory/src",
  "output_mode": "files_with_matches"
}
```

**Tool call: search_files**

```json
{
  "pattern": "session.*title|title.*session|generic.*title|generateTitle|sessionTitle",
  "path": "/Volumes/AI/agentmemory/src",
  "output_mode": "content",
  "-i": "true"
}
```

### 🤖 Assistant — 2026-07-17T12:34:49Z

<details><summary>Reasoning</summary>

There's already a `hermes-sessions.ts` module and an `events.ts` trigger that handles session title lookup. Let me look at both files to understand the current behavior and what the issue is.

Let me read `src/triggers/events.ts` and `src/state/hermes-sessions.ts` in full.

</details>

**Tool call: read_file**

```json
{
  "path": "/Volumes/AI/agentmemory/src/triggers/events.ts"
}
```

**Tool call: read_file**

```json
{
  "path": "/Volumes/AI/agentmemory/src/state/hermes-sessions.ts"
}
```

### 🤖 Assistant — 2026-07-17T12:34:58Z

<details><summary>Reasoning</summary>

So there's already a mechanism to look up the Hermes session title. Let me understand the flow: the `event::session::started` trigger looks up the Hermes title from `~/.hermes/profiles/ai/state.db`. But the user is observing that session titles are "generic" still.

Let me understand the issue. The flow is:
1. A hook fires `agentmemory.session.started` with `sessionId`, `project`, `cwd`, `title?`.
2. `event::session::started` is triggered.
3. If `data.title` is provided, use it. Otherwise look up the Hermes title by sessionId.

So the question is: what's the source `title` here? Where does `data.title` come from? Let me look at the hooks that emit `agentmemory.session.started`. Let me look at the hooks directory.

The problem likely: the hooks emit the session.started event but DO NOT pass a title, AND the Hermes session title lookup by `sessionId` fails because:
- The sessionId from the hook doesn't match the Hermes DB session id, OR
- The Hermes DB path is wrong, OR
- The Hermes DB doesn't store title, OR
- The title isn't set yet at session start (title gets set after first prompt?).

Let me investigate the hooks. Let me find the hook that emits session.started.

</details>

**Tool call: search_files**

```json
{
  "pattern": "session\\.started|session\\.stopped|session\\.ended",
  "target": "files",
  "path": "/Volumes/AI/agentmemory/src"
}
```

**Tool call: search_files**

```json
{
  "pattern": "session\\.started|firstPrompt|summary",
  "path": "/Volumes/AI/agentmemory/src/hooks",
  "output_mode": "content"
}
```

### 🤖 Assistant — 2026-07-17T12:35:04Z

<details><summary>Reasoning</summary>

The hooks aren't in src/hooks? Let me find where hooks are and where the session.started event is published

</details>

**Tool call: search_files**

```json
{
  "pattern": "session.started",
  "file_glob": "*.ts",
  "target": "content"
}
```

**Tool call: search_files**

```json
{
  "patt
