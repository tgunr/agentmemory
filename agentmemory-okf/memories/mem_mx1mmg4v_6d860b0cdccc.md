---
type: Fact
title: # /project-new

source: hermes
session_id: local-2f0d44e6fb4f992bacc38fe53d9b57d
description: # /project-new

source: hermes
session_id: local-2f0d44e6fb4f992bacc38fe53d9b57daa063e4b9a9e065c0147c16946442d594
resource: hermes://session/local-2f0d44e6fb4f992bacc38fe53d9b57daa063e4b9a9e065c0147c1
resource: agentmemory://memory/mem_mx1mmg4v_6d860b0cdccc
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes"]
timestamp: 2026-11-29T10:06:28.933Z
source: agentmemory
strength: 7
---
# Content

# /project-new

source: hermes
session_id: local-2f0d44e6fb4f992bacc38fe53d9b57daa063e4b9a9e065c0147c16946442d594
resource: hermes://session/local-2f0d44e6fb4f992bacc38fe53d9b57daa063e4b9a9e065c0147c16946442d594

# Conversation

- **Session ID:** `local-2f0d44e6fb4f992bacc38fe53d9b57daa063e4b9a9e065c0147c16946442d594`
- **Source:** local
- **Model:** anthropic/claude-opus-4.6
- **Started:** 2026-11-27T16:56:52Z
- **Ended:** 2026-11-27T23:56:11Z
- **Messages:** 46
- **CWD:** `/Users/davec/.hermes`
- **Tokens:** 36 in / 3520 out
- **Est. cost:** $0.9748

---

### 👤 User — 2026-11-27T16:57:33Z

[IMPORTANT: The user has invoked the "project-new" skill, indicating they want you to follow its instructions. The full skill content is loaded below.]

---
name: project-new
description: Use when creating a new project workspace.
version: 2.0.0
tags: [project, workspace, setup, brief]
---

# Project New

## When to Use
Create a new project workspace in the Hermes Desktop Projects system before starting any work
that benefits from tracked structure — CNC/making, writing, research, software, or anything else.
Domain-specific add-ons (e.g. `project-cnc`) layer on top of this generic scaffold.

## Registry: projects.db
The canonical project registry is **`~/.hermes/projects.db`** (SQLite). It holds:
- **`projects`** — id, slug, name, description, primary_path, parent_id, archived
- **`project_folders`** — multiple folders per project (project_id, path, label, is_primary)
- **`project_meta`** — active project, discovery policy

Nesting: `parent_id` on the `projects` table links a child project to its parent. A nested
project's `primary_path` is typically `<parent_path>/<child_name>` (e.g. Equipment → P3 at
`/Volumes/projects/Equipment/P3`).

The `desktop_project` tool creates/switches projects and is the preferred way to register them.
Direct SQLite is used for queries, updates, and setting `parent_id` (the tool doesn't expose
nesting yet).

**`projects.yaml` files under `profiles/` are retired.** Do not read, write, or consult them.
All project metadata lives in `projects.db`.

## Steps

### 1. Ask the questions FIRST — create nothing until all are answered

Every run begins with ONE `clarify` call. Do not create directories, write to `projects.db`,
init git, or call `desktop_project` before the answers come back.

1. **Project name** — free-text: the canonical short name (becomes the folder name and slug).
   Also ask for a one-line description and whether source files already exist somewhere (and
   where), since existing material changes the initial commit.
2. **Category** — single-select: `software/app`, `making/CNC`, `writing/research`,
   `other (I'll describe)`. Recommended first.
3. **Parent project** — single-select built from the current top-level projects in `projects.db`.
   Query first: `sqlite3 ~/.hermes/projects.db "SELECT slug, name FROM projects WHERE parent_id IS NULL AND archived=0 ORDER BY name"`.
   Choices: `None (top-level project)` (recommended), then each existing top-level project.
   A nested project's default path becomes `<parent_primary_path>/<PROJECT_NAME>`.
4. **Project folder location** — the full absolute path to scaffold. Read the registry (Step 2)
   first so the choices are concrete and the recommended option is first:
   - the registered `primary_path` for that project, if one exists in `projects.db`,
   - for a nested project: `<parent_primary_path>/<PROJECT_NAME>`,
   - for a top-level project: `/Volumes/projects/<PROJECT_NAME>` — the canonical default,
   - an "other location" row for anything else (`/Users/davec/Work/...`, a repo path, etc.).

**`/Volumes/projects` is the canonical project root.** Do not default to iCloud
(`~/Library/Mobile Documents/com~apple~CloudDocs/...`), Nextcloud, or `~/Documents`. Projects
belong on the shared Samba volume unless the user explicitly chooses elsewhere.

A missing or skipped answer is not permission to guess. Do not fall back to a home directory,
a profile workspace dir, or iCloud without an explicit answer — re-ask.

The same applies to the free-text parts of question 1. If the reply gives only the name, send a
follow-up `clarify` for the description and the existing-so
