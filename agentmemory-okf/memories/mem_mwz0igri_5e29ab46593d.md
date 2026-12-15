---
type: Fact
title: # Create project under Equipment project

source: hermes
session_id: local-5aa66
description: # Create project under Equipment project

source: hermes
session_id: local-5aa66af51acc445b19d52c980c134321e24d7b7b19a011287d79f01b13c8ee6e
resource: hermes://session/local-5aa66af51acc445b19d52c980c1
resource: agentmemory://memory/mem_mwz0igri_5e29ab46593d
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/Equipment"]
timestamp: 2026-11-29T09:18:14.905Z
source: agentmemory
strength: 7
---
# Content

# Create project under Equipment project

source: hermes
session_id: local-5aa66af51acc445b19d52c980c134321e24d7b7b19a011287d79f01b13c8ee6e
resource: hermes://session/local-5aa66af51acc445b19d52c980c134321e24d7b7b19a011287d79f01b13c8ee6e

# Conversation

- **Session ID:** `local-5aa66af51acc445b19d52c980c134321e24d7b7b19a011287d79f01b13c8ee6e`
- **Source:** local
- **Model:** anthropic/claude-opus-4.6
- **Started:** 2026-11-26T13:44:45Z
- **Messages:** 17
- **CWD:** `/Volumes/projects/Equipment`
- **Tokens:** 20 in / 1514 out
- **Est. cost:** $1.0196

---

### 👤 User — 2026-11-26T13:45:46Z

how do i create a project under Equipment project

### 🤖 Assistant — 2026-11-26T13:45:54Z

<details><summary>Reasoning</summary>

The user is asking about creating a project under the "Equipment" project in the Hermes desktop app. Let me check the relevant skill for desktop projects.

</details>

**Tool call: skill_view**

```json
{
  "name": "hermes-desktop"
}
```

**Tool call: skill_view**

```json
{
  "name": "project-workspace-setup"
}
```

### 🤖 Assistant — 2026-11-26T13:46:14Z

<details><summary>Reasoning</summary>

The user is asking how to create a project under the "Equipment" project. There are two possible meanings:

1. They want to create a new Hermes Desktop project that is a sub-project of "Equipment"
2. They want to create a new project workspace within the /Volumes/projects/Equipment directory

Let me check what "Equipment" is - it looks like the CWD is `/Volumes/projects/Equipment`, so this is likely an existing project. Let me check the projects.db and projects.yaml to understand the current state.

Actually, looking more carefully - Hermes Desktop projects live in `~/.hermes/projects.db` (sqlite). The `project-workspace-setup` skill handles creating project workspaces with `projects.yaml` entries. I'm also wondering whether the user means a sub-project folder under Equipment or a new Hermes Desktop project linked to it. Since this reads as a simple how-to, I'll give a direct answer covering the two systems: Desktop projects in `projects.db`, managed via the UI or `hermes project` CLI, and profile workspace projects in `projects.yaml`, managed through the skill. Given the CWD is `/Volumes/projects/Equipment`, Equipment is probably already

I'm settling on a direct answer: there are two ways to set up projects here, and I'll offer to clarify if the user means something more specific.



</details>

There are two project systems in Hermes — which one depends on what you're after:

### 1. Hermes Desktop Project (sidebar/UI)
Create via the desktop app or CLI:
```bash
hermes project create --name "My Sub-Project" --path /Volumes/projects/Equipment/my-sub-project
```
Or in the desktop app: click the **Projects** status bar item → **New Project** (or use the sidebar `+` button).

Desktop projects live in `~/.hermes/projects.db` and show up in the sidebar for session grouping.

### 2. Workspace scaffold (the full skill-driven setup)
I can run the `project-workspace-setup` workflow, which:
- Creates the folder structure (`work/`, `assets/`, `deliverables/`, `notes/`, `archive/`)
- Writes a project brief
- Registers it in `projects.yaml`
- Initializes a git repo

This is the heavier-weight approach for a project that needs tracked structure.

---

**Which do you need?** If you just want a new project visible in the Desktop sidebar under or alongside Equipment, option 1 is enough. If you want a fully scaffolded workspace with a brief, git, and folder structure, I'll walk through option 2 (I'll ask the three setup questions first).

### 👤 User — 2026-11-26T13:47:36Z

hermes project create --name "P3" --path /Volumes/projects/Equipment/P3

### 🤖 Assistant — 2026-11-26T13:47:41Z

**Tool call: terminal**

```json
{
  "command": "hermes project create --name \"P3\" --path /Volumes/projects/Equipment/P3",
  "timeout": 30
}
```

### 🤖 Assistant — 2026-11-26T13:47:47Z

<details><summary>Reasoning</summary>

The CLI doesn't support `--name` and `--path` flags. Let me check the actual syntax.

</details>

**Tool call: terminal**

```json
{
  "command": "hermes project --help 2>&1; hermes project create --help 2>&1",
  "timeout": 15
}
```

### 🤖 Assistant — 2026-11-26T13:47:52Z

