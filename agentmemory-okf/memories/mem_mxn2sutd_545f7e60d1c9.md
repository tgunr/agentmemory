---
type: Fact
title: # Context compaction handoff summary

source: hermes
session_id: 20260801_070002
description: # Context compaction handoff summary

source: hermes
session_id: 20260801_070002_fbbb8f
resource: hermes://session/20260801_070002_fbbb8f

# Conversation

- **Session ID:** `20260801_070002_fbbb8f`
- 
resource: agentmemory://memory/mem_mxn2sutd_545f7e60d1c9
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes/profiles/cc"]
timestamp: 2026-12-14T09:34:13.900Z
source: agentmemory
strength: 7
---
# Content

# Context compaction handoff summary

source: hermes
session_id: 20260801_070002_fbbb8f
resource: hermes://session/20260801_070002_fbbb8f

# Conversation

- **Session ID:** `20260801_070002_fbbb8f`
- **Source:** desktop
- **Model:** qwen3:4B
- **Started:** 2026-08-01T12:00:03Z
- **Ended:** 2026-08-26T17:29:28Z
- **Messages:** 567
- **CWD:** `/Users/davec/.hermes/profiles/cc`
- **Tokens:** 1982611 in / 35023 out

---

### 👤 User — 2026-08-01T12:00:04Z

When I click on the project CNC, it makes the Running Horses project pop up to the top and that changes the folder to running Horses. I don't understand why it's doing that. When I click on CNC and make it active, when I click on add a new session, it should remain on CNC.

### 🤖 Assistant — 2026-08-01T12:00:14Z

<details><summary>Reasoning</summary>

Let me understand the user's issue. They're using the Hermes desktop app with a project system. When they click on the "CNC" project, it makes the "Running Horses" project pop up to the top and changes the folder context. When they click on "CNC" to make it active and then click "Add a new session," it should remain on the "CNC" project but instead switches to "Running Horses."

This seems like a bug in the Hermes desktop app's project switching logic. Let me first look at the relevant skill to understand how projects work in Hermes, then investigate the issue.

Let me check the hermes-workspace-context skill and also look at the projects system. The user mentioned two project systems: projects.yaml (CLI, supports parent nesting) vs projects.db (Desktop sidebar, flat schema — needs parent_id for hierarchy).

Let me start by understanding the current state. I should look at the workspace context skill and the relevant project files.

</details>

**Tool call: skill_view**

```json
{
  "name": "hermes-workspace-context"
}
```

**Tool call: session_search**

```json
{
  "query": "CNC project Running Horses active",
  "limit": 5
}
```

### 🤖 Assistant — 2026-08-01T12:00:22Z

<details><summary>Reasoning</summary>

Let me understand the issue better. The user is saying:

1. When they click on the "CNC" project, a "Running Horses" project pops up to the top and changes the folder to Running Horses.
2. When they click on CNC and make it active, when they click "Add a new session," it should remain on CNC.

This sounds like a Desktop app UI issue in the Hermes app. Let me look at the Desktop-side project management. The user mentioned projects in the Desktop app - this likely relates to the sidebar project management in the Hermes Desktop app.

Let me check the Hermes Agent skill for Desktop-specific project management issues, and also look at the inspecting-hermes-desktop-dom skill since this is clearly a Desktop GUI issue.

</details>

**Tool call: skill_view**

```json
{
  "name": "inspecting-hermes-desktop-dom"
}
```

**Tool call: skill_view**

```json
{
  "name": "hermes-agent"
}
```

### 🤖 Assistant — 2026-08-01T12:00:34Z

<details><summary>Reasoning</summary>

Now I understand the issue. The user is describing a UI behavior problem in the Hermes Desktop app. When they click on the "CNC" project in what appears to be a project sidebar or project list, it's bringing "Running Horses" to the top and changing the active project/folder instead of staying on CNC.

Let me inspect the live Desktop DOM to understand the UI structure and what's happening. But first, let me check if there's a CDP port available.

Actually, the user is describing this from their perspective — they're using the Hermes desktop app and seeing this behavior. Let me try to capture the desktop to see what's happening.

Let me first check if the Hermes desktop app is running and if I can inspect it.

</details>

**Tool call: terminal**

```json
{
  "command": "curl -s --max-time 3 http://127.0.0.1:9222/json/version 2>/dev/null || echo \"No CDP port found\"",
  "timeout": 5
}
```

**Tool call: terminal**

```json
{
  "command": "ps aux | grep -i \"hermes\\|electron\\|hgui\" | grep -v grep | head -20",
  "timeout": 5
}
```

### 🤖 Assistant — 2026-08-01T12:00:42Z

<details><summary>Reasoning</summary>

The Herm
