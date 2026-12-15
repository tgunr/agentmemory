---
type: Fact
title: # Fix combinedScore null vector index bug

source: hermes
session_id: 20260716_0
description: # Fix combinedScore null vector index bug

source: hermes
session_id: 20260716_035657_9db370
resource: hermes://session/20260716_035657_9db370

# Conversation

- **Session ID:** `20260716_035657_9db37
resource: agentmemory://memory/mem_mxn2cg70_a296339cc0b4
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/uv/Love State"]
timestamp: 2026-12-14T09:31:12.268Z
source: agentmemory
strength: 7
---
# Content

# Fix combinedScore null vector index bug

source: hermes
session_id: 20260716_035657_9db370
resource: hermes://session/20260716_035657_9db370

# Conversation

- **Session ID:** `20260716_035657_9db370`
- **Source:** tui
- **Model:** kilo-auto/efficient
- **Started:** 2026-07-16T08:56:57Z
- **Ended:** 2026-08-26T19:22:16Z
- **Messages:** 119
- **CWD:** `/Volumes/projects/uv/Love State`
- **Tokens:** 92493 in / 29363 out
- **Est. cost:** $0.2197

---

### 👤 User — 2026-07-16T08:56:58Z

from the previous two sessions, the next step (to fix the vector index)
The combinedScore: null issue is the highest-value remaining bug. The cleanest path is to add a vector.size field to the /livez response and an embeddingEnabled flag to /config/flags — that would let the UI distinguish "no embedding provider" from "provider present but index empty" and surface the real root cause

### 🤖 Assistant — 2026-07-16T08:57:12Z

<details><summary>Reasoning</summary>

The user wants me to fix the vector index issue by:
1. Adding a `vector.size` field to the `/livez` response
2. Adding an `embeddingEnabled` flag to `/config/flags`

This is in the agentmemory project. Let me first search for the relevant sessions to get context, then look at the codebase to understand the current implementation.

Let me start by searching for relevant sessions and looking at the codebase structure.

</details>

**Tool call: session_search**

```json
{
  "query": "vector index combinedScore null embeddingEnabled",
  "limit": 3
}
```

**Tool call: search_files**

```json
{
  "pattern": "livez",
  "path": "/Volumes/AI/agentmemory"
}
```

**Tool call: search_files**

```json
{
  "pattern": "config/flags",
  "path": "/Volumes/AI/agentmemory"
}
```

### 🤖 Assistant — 2026-07-16T08:57:26Z

<details><summary>Reasoning</summary>

Good, I have context from the previous session and the file locations. Now I need to look at:
1. The `/livez` endpoint implementation to understand its current response shape
2. The `/config/flags` endpoint implementation
3. The vector index code to understand how to get the size

Let me find the actual route handlers for these endpoints.

</details>

**Tool call: search_files**

```json
{
  "path": "/Volumes/AI/agentmemory/src",
  "pattern": "livez.*handler|handleLivez|\\/livez"
}
```

**Tool call: search_files**

```json
{
  "path": "/Volumes/AI/agentmemory/src",
  "pattern": "config.flags|configFlags|handleConfigFlags"
}
```

**Tool call: search_files**

```json
{
  "path": "/Volumes/AI/agentmemory/src",
  "pattern": "vectorIndex|vector\\.size|vectorSize"
}
```

### 🤖 Assistant — 2026-07-16T08:57:34Z

**Tool call: read_file**

```json
{
  "path": "/Volumes/AI/agentmemory/src/index.ts",
  "offset": 1,
  "limit": 450
}
```

**Tool call: search_files**

```json
{
  "pattern": "livez.*schema|getLivezSchema|livezResponse|livez.*route",
  "path": "/Volumes/AI/agentmemory/src"
}
```

### 🤖 Assistant — 2026-07-16T08:57:40Z

**Tool call: read_file**

```json
{
  "path": "/Volumes/AI/agentmemory/src/triggers/api.ts",
  "limit": 300,
  "offset": 130
}
```

### 🤖 Assistant — 2026-07-16T08:57:45Z

**Tool call: search_files**

```json
{
  "pattern": "getBoundViewerPort|getViewerSkipped|viewerSkipped",
  "path": "/Volumes/AI/agentmemory/src",
  "output_mode": "files_only"
}
```

### 🤖 Assistant — 2026-07-16T08:57:51Z

**Tool call: read_file**

```json
{
  "path": "/Volumes/AI/agentmemory/src/viewer/server.ts"
}
```

### 🤖 Assistant — 2026-07-16T08:57:57Z

**Tool call: search_files**

```json
{
  "pattern": "detectEmbeddingProvider|getVectorIndex|setVectorIndex",
  "path": "/Volumes/AI/agentmemory/src"
}
```

**Tool call: read_file**

```json
{
  "path": "/Volumes/AI/agentmemory/src/functions/search.ts"
}
```

### 🤖 Assistant — 2026-07-16T08:58:03Z

**Tool call: read_file**

```json
{
  "path": "/Volumes/AI/agentmemory/src/config.ts",
  "offset": 180,
  "limit": 60
}
```

### 🤖 Assistant — 2026-07-16T08:58:17Z

**Tool call: read_file**

```json
{
  "path": "/Volumes/AI/agentmemory/src/state/vector-index.ts"
}
```

### 🤖 Assistant — 2026-07-16T08:58:24Z

**Tool call: read_file**

```json
{
  "path": "/Volumes
