---
type: Fact
title: # Verifying project creation storage location

source: hermes
session_id: 202607
description: # Verifying project creation storage location

source: hermes
session_id: 20260727_144139_1abe5a
resource: hermes://session/20260727_144139_1abe5a

# Conversation

- **Session ID:** `20260727_144139_1
resource: agentmemory://memory/mem_mxn2dr34_e4473f153aef
tags: ["okf", "okf-hermes", "hermes", "/Volumes/AI/agentmemory"]
timestamp: 2026-12-14T09:33:17.117Z
source: agentmemory
strength: 7
---
# Content

# Verifying project creation storage location

source: hermes
session_id: 20260727_144139_1abe5a
resource: hermes://session/20260727_144139_1abe5a

# Conversation

- **Session ID:** `20260727_144139_1abe5a`
- **Source:** cli
- **Model:** tencent/hy3:free
- **Started:** 2026-07-27T19:43:03Z
- **Ended:** 2026-07-27T20:29:31Z
- **Messages:** 55
- **CWD:** `/Volumes/AI/agentmemory`
- **Tokens:** 156734 in / 19967 out

---

### 👤 User — 2026-07-27T19:43:03Z

Our projects are set up to be available in every profile. That is, if I say /project create a new project in this current profile, will it create the project in /volume/AI/projects?

### 🤖 Assistant — 2026-07-27T19:43:15Z

<details><summary>Reasoning</summary>

The user is asking about how projects work across profiles. Specifically, they want to know: if they run `/project create` in the current profile, will it create the project in `/volume/AI/projects`?

Let me look at the context. There's a `projects` skill mentioned in the available skills:

```
productivity: Skills for document creation, presentations, spreadsheets, and other productivity workflows.
    - google-workspace: Gmail, Calendar, Drive, Docs, Sheets via gws CLI or Python.
    - projects: Project registry for the Hermes Desktop sidebar (SQLite-b...
```

Wait, the user mentions `/volume/AI/projects` but the actual path is `/Volumes/AI/projects` (note: Volumes has an 's'). Let me investigate the projects skill to understand how it works and where projects are stored.

Let me look at the projects skill and understand the storage mechanism. The user is asking a factual question about how the projects feature works across profiles. Let me investigate.

Let me load the projects skill and look at the relevant

</details>

**Tool call: skill_view**

```json
{
  "name": "projects"
}
```

**Tool call: search_files**

```json
{
  "pattern": "projects",
  "target": "files",
  "path": "/Users/davec/.hermes"
}
```

### 🤖 Assistant — 2026-07-27T19:43:23Z

<details><summary>Reasoning</summary>

The user is asking a specific question: if they run `/project create a new project in this current profile`, will it create the project in `/volume/AI/projects`?

Let me understand. The skill says projects are per-profile. The "Projects" feature has two layers:
1. Per-profile YAML registry (`~/.hermes/profiles/<name>/projects.yaml`) — used by the `projects.py` script with `/project` commands presumably.
2. Global `~/.hermes/projects.db` SQLite — used by the Desktop sidebar.

The user asks specifically: when they say `/project create a new project in this current profile`, does it create the project in `/volume/AI/projects`?

Let me think about what `/project` actually does. The skill mentions a `/projects` slash-command routing in the `cc` profile. There may be a slash command. Let me check.

Actually the key question is about WHERE the project is stored. The user has 9 profiles. They want to know if projects created in the current profile go to `/volume/AI/projects` (a shared location) or to the per-profile registry.

Let me check the actual `projects.py` script to understand the default path behavior and whether there's any `/volume/AI/projects` concept. Also let me check the slash command `/project`.

Let me search for the slash command and the projects path

</details>

**Tool call: search_files**

```json
{
  "pattern": "/Volumes/AI/projects",
  "path": "/Users/davec/.hermes"
}
```

**Tool call: search_files**

```json
{
  "pattern": "project",
  "target": "files",
  "path": "/Users/davec/.hermes",
  "limit": 100
}
```

**Tool call: read_file**

```json
{
  "path": "/Users/davec/.hermes/profiles/ai/skills/productivity/projects/scripts/projects.py",
  "limit": 120
}
```

### 🤖 Assistant — 2026-07-27T19:43:28Z

<details><summary>Reasoning</summary>

Let me look at how `/project` slash command routes. The user asked about `/project create`. Let me find where slash commands are defined. Also I need to understand the workspace path resolution for `create`. The key question: does creating a project put it in `/Volumes/AI/projects`?

Looking at the scaffold logic, when you `create` a 
