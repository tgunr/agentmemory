---
type: Fact
title: # Delete one of two agentmemory projects

source: hermes
session_id: 20260826_15
description: # Delete one of two agentmemory projects

source: hermes
session_id: 20260826_151050_b6b001
resource: hermes://session/20260826_151050_b6b001

# Conversation

- **Session ID:** `20260826_151050_b6b001
resource: agentmemory://memory/mem_mxn2fp08_72185fcd92dc
tags: ["okf", "okf-hermes", "hermes", "/Volumes/davec"]
timestamp: 2026-12-14T09:36:19.086Z
source: agentmemory
strength: 7
---
# Content

# Delete one of two agentmemory projects

source: hermes
session_id: 20260826_151050_b6b001
resource: hermes://session/20260826_151050_b6b001

# Conversation

- **Session ID:** `20260826_151050_b6b001`
- **Source:** desktop
- **Model:** tencent/hy3:free
- **Started:** 2026-08-26T20:10:50Z
- **Ended:** 2026-08-30T03:25:05Z
- **Messages:** 51
- **CWD:** `/Volumes/davec`
- **Tokens:** 55637 in / 12610 out

---

### 👤 User — 2026-08-26T20:10:52Z

There are two agentmemory projects only need one.

### 🤖 Assistant — 2026-08-26T20:10:59Z

<details><summary>Reasoning</summary>

The user says "There are two agentmemory projects only need one." This is vague. Let me understand the context. The user is referring to agentmemory. There seem to be two agentmemory projects. Let me investigate.

Let me check the agentmemory MCP tools and the projects. Let me first look at the memory projects.

The user wants to consolidate two agentmemory projects into one. Let me explore what's there.

Let me use the agentmemory tools to list memory

</details>

**Tool call: tool_call**

```json
{
  "name": "mcp__agentmemory__memory_profile",
  "arguments": {}
}
```

**Tool call: tool_call**

```json
{
  "name": "mcp__basic_memory__list_memory_projects",
  "arguments": {}
}
```

### 🤖 Assistant — 2026-08-26T20:11:04Z

<details><summary>Reasoning</summary>

The basic_memory tool failed. Let me focus on agentmemory. I need to know what projects exist. Let me list the projects. There's a memory_projects tool. Let me check what tools are available for listing projects.

From the deferred tool catalog, agentmemory tools include mcp__agentmemory__memory_profile which requires a project. There might be a way to list projects. Let me look at what's available. Actually, the user says "two agentmemory projects only need one." Let me find where projects are stored. The data directory is /Users/davec/data/agentmemory per memory.

Let me list the directory.

</details>

**Tool call: terminal**

```json
{
  "command": "ls -la /Users/davec/data/agentmemory/ 2>&1; echo \"---\"; ls -la /Users/davec/data/ 2>&1"
}
```

### 🤖 Assistant — 2026-08-26T20:11:12Z

<details><summary>Reasoning</summary>

There are two "agentmemory projects" — likely `consolidated-okf` and `hermes-okf` or something. Let me look more carefully. The user says "There are two agentmemory projects only need one."

Let me look at the hermes config to understand how agentmemory projects are configured. Let me check the agentmemory project structure - it uses project paths. Let me look at the basic-memory projects.

Actually wait, there are a few directories in /Users/davec/data/:
- agentmemory (the running service's data)
- consolidated-okf
- hermes-okf
- kilo-okf

These okf ones might be agentmemory projects. Let me investigate the agentmemory configuration to understand what "projects" means here. Let me check the agentmemory service

</details>

**Tool call: terminal**

```json
{
  "command": "echo \"=== agentmemory dir ===\"; ls -la /Users/davec/data/agentmemory/data/ 2>&1; echo; echo \"=== find .env / agentmemory config ===\"; find /Users/davec/data -maxdepth 3 -iname \"*.env\" -o -iname \"agentmemory*.json\" -o -iname \"config*.yaml\" 2>/dev/null | head -50; echo; echo \"=== kilo-okf ===\"; ls -la /Users/davec/data/kilo-okf/ 2>&1; echo \"=== hermes-okf ===\"; ls -la /Users/davec/data/hermes-okf/ 2>&1 | head; echo \"=== consolidated-okf ===\"; ls -la /Users/davec/data/consolidated-okf/ 2>&1"
}
```

### 🤖 Assistant — 2026-08-26T20:11:19Z

<details><summary>Reasoning</summary>

This `/Users/davec/data/` looks like the OKF (Obsidian Knowledge Foundation?) storage, not necessarily the agentmemory "projects" the user means. The user says "There are two agentmemory projects only need one." 

The agentmemory project concept — in the agentmemory MCP tools, there's a "project" parameter. Let me check the agentmemory config to understand what projects exist. The service runs on port 3113, data dir /Users/davec/data/agentmemory. But the project registry might be elsewhere.

Let me look for the agentmemory configuration that defines projects. There may be 
