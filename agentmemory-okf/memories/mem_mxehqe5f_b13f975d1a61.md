---
type: Fact
title: # /project-new #5

source: hermes
session_id: local-cb212946d71af3d4dcf4524fda1a
description: # /project-new #5

source: hermes
session_id: local-cb212946d71af3d4dcf4524fda1a6e43f67f5c8d0f6b20c9393ef26e6d0f7289
resource: hermes://session/local-cb212946d71af3d4dcf4524fda1a6e43f67f5c8d0f6b20c939
resource: agentmemory://memory/mem_mxehqe5f_b13f975d1a61
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/Software/Xtool Studio"]
timestamp: 2026-12-11T09:36:39.043Z
source: agentmemory
strength: 7
---
# Content

# /project-new #5

source: hermes
session_id: local-cb212946d71af3d4dcf4524fda1a6e43f67f5c8d0f6b20c9393ef26e6d0f7289
resource: hermes://session/local-cb212946d71af3d4dcf4524fda1a6e43f67f5c8d0f6b20c9393ef26e6d0f7289

# Conversation

- **Session ID:** `local-cb212946d71af3d4dcf4524fda1a6e43f67f5c8d0f6b20c9393ef26e6d0f7289`
- **Source:** local
- **Model:** subq-savant-latest
- **Started:** 2026-12-03T19:05:33Z
- **Ended:** 2026-12-04T13:37:47Z
- **Messages:** 24
- **CWD:** `/Volumes/projects/Software/Xtool Studio`
- **Tokens:** 32553 in / 3016 out

---

### 👤 User — 2026-12-03T19:05:35Z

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
4. **Project folder location** — the full absolute path for the project. Read the registry
   (Step 2) first so the choices are concrete and the recommended option is first:
   - the registered `primary_path` for that project, if one exists in `projects.db`,
   - for a nested project: `<parent_primary_path>/<PROJECT_NAME>`,
   - for a top-level project: `/Volumes/projects/<PROJECT_NAME>` — the canonical default,
   - an "other location" row for anything else (`/Users/davec/Work/...`, a repo path, etc.).
5. **Scaffold** — single-select: whether to create the standard directory scaffold
   (`work/`, `assets/`, `deliverables/`, `notes/`, `archive/`) inside the project folder.
   Choices: `Yes — create standard scaffold` (recommended), `No — just register the project`.
   When the user says no, skip Steps 4–6 (directory creation, brief, git init) and only
   register in `projects.db` (Step 3). The project folder itself (`mkdir -p`) is still created
   if it doesn't exist.
6. **Migration** — only ask this if the chosen parent project or the project itself has a
   `primary_path` on
