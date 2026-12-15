---
type: Fact
title: # List /projects contents

source: hermes
session_id: 20260828_113100_c82f99
res
description: # List /projects contents

source: hermes
session_id: 20260828_113100_c82f99
resource: hermes://session/20260828_113100_c82f99

# Conversation

- **Session ID:** `20260828_113100_c82f99`
- **Source:**
resource: agentmemory://memory/mem_mxn2fydu_09fca2ec712d
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/CarltonCrafted"]
timestamp: 2026-12-14T09:36:36.334Z
source: agentmemory
strength: 7
---
# Content

# List /projects contents

source: hermes
session_id: 20260828_113100_c82f99
resource: hermes://session/20260828_113100_c82f99

# Conversation

- **Session ID:** `20260828_113100_c82f99`
- **Source:** tui
- **Model:** tencent/hy3:free
- **Started:** 2026-08-28T16:31:34Z
- **Ended:** 2026-08-29T08:33:24Z
- **Messages:** 136
- **CWD:** `/Volumes/projects/CarltonCrafted`
- **Tokens:** 144151 in / 47106 out

---

### 👤 User — 2026-08-28T16:31:34Z

[IMPORTANT: The user has invoked the "projects" skill, indicating they want you to follow its instructions. The full skill content is loaded below.]

---
name: projects
description: >-
  Generic per-profile project registry for organizing and tracking work across
  any domain. Create, list, switch, annotate, and filter projects by status
  and category. Data lives per-profile (~/.hermes/projects.yaml or
  ~/.hermes/profiles/<name>/projects.yaml). Works with any Hermes profile.
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [projects, organization, productivity, workflow, registry]
    related_skills: [hermes-workspace-context, hermes-agent]
---

# Projects

Generic per-profile project registry. Every Hermes profile gets its own
`projects.yaml` for tracking work — separate data, same API.

## When to Use

Use this skill when the user:
- Wants to organize their work into named projects
- Asks to list, create, update, delete, or archive a project
- Wants to **nest projects into a hierarchy** (e.g. a "UV" parent holding
  general knowledge, with `coins` and `eufy-e1-magenta` as subprojects)
- Wants to **move/re-parent** a project and keep its folder in sync on disk
- Wants to switch to (or detect) a specific project's working directory
- Wants to add notes or track progress on a specific project
- Wants to filter projects by status, category, or tag
- Mentions "my projects", "what am I working on", "what's active", etc.
- Wants to **start a new session for a specific project** ("work on project X",
  "start a session for the USPIS project")
- Asks **"what have we done on project X?"** or "show me the project context"
- Wants to **link or unlink a session** to a project
- Says "what did we last do?" and a project can be detected from cwd

## Slash Command: `/projects`

`/projects` is itself a registered skill command. Typing `/projects <anything>`
loads this skill with `<anything>` as the user instruction, so the agent
runs the matching subcommand. This is the recommended entry point:

- `/projects list` — list active projects
- `/projects tree` — show the project hierarchy (parent → children)
- `/projects create <name> [--parent <parent>] …` — create a project
- `/projects move <name> --parent <newparent>` — re-parent and relocate
- `/projects show <name>`, `/projects delete <name>`, etc.

Because it routes through the agent, free-form phrasing also works
("/projects show my uv stuff"). If you want a zero-token shortcut for the
common case, add the quick commands in the *Quick commands in config.yaml*
section below (e.g. `/pl`, `/ptree`).

## How It Works

### Data Location

The registry is a single `projects.yaml` per profile:

| Profile | Registry path |
|---------|---------------|
| default (no `$HERMES_PROFILE`) | `~/.hermes/projects.yaml` |
| named (`$HERMES_PROFILE=cnc`)  | `~/.hermes/profiles/cnc/projects.yaml` |

Override with `$HERMES_PROJECT_FILE` for tests or custom locations.

### The Manager Script

All operations go through:
```
python3 ~/.hermes/skills/productivity/projects/scripts/projects.py [options] <command> [args]
```

Create a shell function for convenience (add to `~/.zshrc` or similar):
```bash
proj() { python3 ~/.hermes/skills/productivity/projects/scripts/projects.py "$@"; }
```

### Quick Command Reference

| Command | Purpose |
|---------|---------|
| `list [--status S] [--category C] [--tag T] [--archived]` | Show projects (active by default) |
| `tree [--status S] [--archived]` | Show projects as a hierarchy (parent → children) |
| `show <name>` | Detailed view of one project (includes linked sessions) |
| `create <name> 
