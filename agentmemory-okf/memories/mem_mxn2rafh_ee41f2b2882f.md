---
type: Fact
title: # cc profile project registry overview

source: hermes
session_id: 20260727_1111
description: # cc profile project registry overview

source: hermes
session_id: 20260727_111129_ce86e9
resource: hermes://session/20260727_111129_ce86e9

# Conversation

- **Session ID:** `20260727_111129_ce86e9`

resource: agentmemory://memory/mem_mxn2rafh_ee41f2b2882f
tags: ["okf", "okf-hermes", "hermes", "hermes://session/20260727_111129_ce86e9"]
timestamp: 2026-12-14T09:33:00.457Z
source: agentmemory
strength: 7
---
# Content

# cc profile project registry overview

source: hermes
session_id: 20260727_111129_ce86e9
resource: hermes://session/20260727_111129_ce86e9

# Conversation

- **Session ID:** `20260727_111129_ce86e9`
- **Source:** tui
- **Model:** tencent/hy3:free
- **Started:** 2026-07-27T16:11:46Z
- **Ended:** 2026-07-30T10:42:36Z
- **Messages:** 217
- **Tokens:** 256595 in / 73325 out

---

### 👤 User — 2026-07-27T16:11:46Z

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
- Wants to switch to (or detect) a specific project's working directory
- Wants to add notes or track progress on a specific project
- Wants to filter projects by status, category, or tag
- Mentions "my projects", "what am I working on", "what's active", etc.
- Wants to **start a new session for a specific project** ("work on project X",
  "start a session for the USPIS project")
- Asks **"what have we done on project X?"** or "show me the project context"
- Wants to **link or unlink a session** to a project
- Says "what did we last do?" and a project can be detected from cwd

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
| `show <name>` | Detailed view of one project (includes linked sessions) |
| `create <name> [-d desc] [-c cat] [-t tags] [--path /dir]` | Add a new project |
| `update <name> [-d desc] [-c cat] [-t tags] [--path /dir] [--status S]` | Modify fields |
| `delete <name> [--force]` | Remove permanently (must archive first unless --force) |
| `archive <name>` | Soft-delete (status → archived) |
| `restore <name>` | Bring archived project back to active |
| `note <name> "text"` | Append timestamped note |
| `notes <name>` | Show all notes for a project |
| `switch <name>` | Print the project's path (for cd / cwd) |
| `detect` | Identify project matching current working directory |
| `stats` | Summary counts by status and category |
| `export` | Dump full registry as JSON |
| `link-session <name> <session_id> [note]` | Link a session to a project |
| `unlink-session <name> <session_id>` | Remove session link from project |

Tags are comma-separated at create/update time: `-t cnc,epoxy,signage`.

### Project Schema

Each project in `projects.yaml` looks like:
```yaml
- name: river-table
  description: "8ft walnut epoxy river table"
  category: furniture
  tags: [epoxy, walnut, large-format]
  status: active          # active | paused | completed | archive
