---
type: Fact
title: # Weighing local changes against upstream PR #2

source: hermes
session_id: loca
description: # Weighing local changes against upstream PR #2

source: hermes
session_id: local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d
resource: hermes://session/local-3537f260e4f3f65824c4
resource: agentmemory://memory/mem_mwz0ie4q_0d63e812a79a
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes"]
timestamp: 2026-11-27T13:23:44.682Z
source: agentmemory
strength: 7
---
# Content

# Weighing local changes against upstream PR #2

source: hermes
session_id: local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d
resource: hermes://session/local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d

# Conversation

- **Session ID:** `local-3537f260e4f3f65824c47235144d8755353fc134eeab7fe15a70309f98a67d8d`
- **Source:** local
- **Model:** kilo-auto/free
- **Started:** 2026-11-24T13:53:02Z
- **Messages:** 139
- **CWD:** `/Users/davec/.hermes`
- **Tokens:** 564099 in / 22242 out

---

### 👤 User — 2026-11-24T12:47:59Z

The flat structure of projects is becoming cumbersome. What are the upstream thoughts and ideas to moving to a heirarchial or other structure?

### 🤖 Assistant — 2026-11-24T12:48:21Z

<details><summary>Reasoning</summary>

The user is asking about "upstream thoughts and ideas to moving to a hierarchical or other structure" for projects. This seems to be about the Hermes desktop app's Projects system (mentioned in context: "Hermes desktop Projects live in ~/.hermes/projects.db (sqlite); desktop_project tool has no rename — edit name+slug in DB, verify with list.").

Let me search the repo for any existing thoughts, designs, or code related to hierarchical project structures, nested projects, folders, etc.

Let me look at the repository structure first and search for relevant content.

</details>

**Tool call: search_files**

```json
{
  "pattern": "hierarch|nested|folder|subproject|sub-project|parent project",
  "path": "/Users/davec/.hermes",
  "limit": 50
}
```

**Tool call: search_files**

```json
{
  "pattern": "projects\\.db|desktop_project|project.*structure|workspace",
  "path": "/Users/davec/.hermes",
  "limit": 50
}
```

### 🤖 Assistant — 2026-11-24T12:48:41Z

<details><summary>Reasoning</summary>

Interesting! There's a `skills/productivity/projects` skill with `scripts/projects.py` that mentions hierarchy, moving under a parent nests the workspace folder under parent path. Let me load that skill and read the projects.py script. Also the session-transfer references mention `project_folders` table in projects.db. This suggests there IS an existing hierarchical project structure concept (project_folders, nesting under parents).

Let me read:
1. `skills/productivity/projects/SKILL.md`
2. `skills/productivity/projects/scripts/projects.py`
3. `skills/rare/session-transfer/references/bulk-profile-migration.md` (mentions project_folders)
4. Check projects.db schema directly via sqlite3

Let me batch these.

</details>

**Tool call: read_file**

```json
{
  "path": "/Users/davec/.hermes/skills/productivity/projects/SKILL.md"
}
```

**Tool call: read_file**

```json
{
  "path": "/Users/davec/.hermes/skills/productivity/projects/scripts/projects.py"
}
```

**Tool call: read_file**

```json
{
  "path": "/Users/davec/.hermes/skills/rare/session-transfer/references/bulk-profile-migration.md"
}
```

### 🤖 Assistant — 2026-11-24T12:48:46Z

<details><summary>Reasoning</summary>

Now I have a good picture. There are two project registry systems:

1. `~/.hermes/projects.db` (SQLite) — used by the Hermes desktop app (desktop_project tool), with tables: `projects`, `project_folders`, `project_meta`, `discovered_repos`. The desktop app has no rename — you edit name+slug in DB.

2. `~/.hermes/projects.yaml` (per-profile) — managed by `skills/productivity/projects/scripts/projects.py`, which supports full hierarchy: parent links, tree view, nesting on disk, cycle detection, etc.

The user asks about "upstream thoughts and ideas to moving to a hierarchical or other structure" for projects. This likely refers to the Hermes desktop app's Projects (flat list in sidebar) moving to hierarchical folders/nesting.

Let me check:
- The projects.db schema directly
- Whether there's any design doc about hierarchical projects in the Hermes desktop app
- The config.yaml for projects config
- Any references to "desktop-projects" or sidebar grouping

Let me look at the projects.db and search for design docs.

</details>

**Tool call: terminal**

```json
{
  "command": "sqlite3 ~/.hermes/projects.db \".schema\" 2>&1; echo \"---TABLES---\"; sqlite3 ~/.hermes/projects.db \".tables\" 2>&1"
}
```

**Tool call: search_files**

```json
{
  "limit"
