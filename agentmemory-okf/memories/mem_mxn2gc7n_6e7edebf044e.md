---
type: Fact
title: # Fix duplicate agentmemory side panel projects

source: hermes
session_id: 2026
description: # Fix duplicate agentmemory side panel projects

source: hermes
session_id: 20260829_222045_99a6be
resource: hermes://session/20260829_222045_99a6be

# Conversation

- **Session ID:** `20260829_222045
resource: agentmemory://memory/mem_mxn2gc7n_6e7edebf044e
tags: ["okf", "okf-hermes", "hermes", "/Volumes"]
timestamp: 2026-12-14T09:37:12.359Z
source: agentmemory
strength: 7
---
# Content

# Fix duplicate agentmemory side panel projects

source: hermes
session_id: 20260829_222045_99a6be
resource: hermes://session/20260829_222045_99a6be

# Conversation

- **Session ID:** `20260829_222045_99a6be`
- **Source:** desktop
- **Model:** kilo-auto/free
- **Started:** 2026-08-30T03:21:23Z
- **Ended:** 2026-08-30T03:25:05Z
- **Messages:** 11
- **CWD:** `/Volumes`
- **Tokens:** 41265 in / 1477 out

---

### 👤 User — 2026-08-30T03:21:23Z

I am seeing two agentmemory projects in the side panel, there should only be one

### 🤖 Assistant — 2026-08-30T03:21:31Z

<details><summary>Reasoning</summary>

The user is seeing two agentmemory projects in the side panel when there should only be one. Let me first understand what's happening by looking at the Hermes desktop app. I should use the computer_use tool to take a screenshot to see what the user is seeing, and then investigate the project configuration.

Let me start by taking a screenshot of the Hermes desktop app to see the side panel with the duplicate projects.

</details>

**Tool call: computer_use**

```json
{
  "action": "capture",
  "app": "Hermes",
  "mode": "som"
}
```

### 🤖 Assistant — 2026-08-30T03:21:48Z

<details><summary>Reasoning</summary>

I can see the issue from the screenshot. In the Projects section, there are two "agentmemory" entries. Let me look more carefully at the element data to understand what's happening.

From the elements, I can see:
- Index 37: "Reorder agentmemory Open agentmemory Actions New session in agentmemory" at y=884
- Index 39: "Open agentmemory" at bounds [1380, 889, 160, 39]
- Index 54: "Reorder agentmemory Open agentmemory Show agentmemory sessions Actions New session in agentmemory" at y=1037
- Index 56: "Open agentmemory" at bounds [1380, 1043, 160, 38]

So there are indeed two agentmemory entries in the projects list. Let me look at the projects skill to understand how to fix this.

</details>

**Tool call: skill_view**

```json
{
  "name": "projects"
}
```

**Tool call: read_file**

```json
{
  "path": "/Users/davec/.hermes/skills/projects/SKILL.md"
}
```

### 🤖 Assistant — 2026-08-30T03:22:03Z

<details><summary>Reasoning</summary>

Based on the sidebar capture, I can clearly see there are two `agentmemory` entries in the Projects list. Let me query the SQLite database to inspect the exact rows and figure out which one to keep. The active profile is `ai`, so the sidebar DB is `~/.hermes/profiles/ai/projects.db`.

Let me query it now to see the duplicate projects and their IDs/folders.

</details>

**Tool call: terminal**

```json
{
  "command": "PROJDB=\"$HOME/.hermes/profiles/ai/projects.db\"\necho \"PROFILE_DB=$PROJDB\"\necho \"--- projects rows named agentmemory ---\"\nsqlite3 \"$PROJDB\" \"SELECT id, slug, name, description, primary_path, created_at, archived FROM projects WHERE name LIKE '%agentmemory%';\"\necho \"--- folders for those projects ---\"\nsqlite3 \"$PROJDB\" \"SELECT project_id, path, label, is_primary, added_at FROM project_folders WHERE project_id IN (SELECT id FROM projects WHERE name LIKE '%agentmemory%') ORDER BY project_id, is_primary DESC;\"",
  "timeout": 30
}
```

### 🤖 Assistant — 2026-08-30T03:22:13Z

<details><summary>Reasoning</summary>

I can see the duplicate clearly now:

1. **Original project**: `id=ec1fdb9f-cab9-4471-8d89-33797906d1ca`, slug=`agentmemory`, has primary path `/Volumes/AI/agentmemory` + secondary `/Users/davec/.hermes/profiles/ai/workspace/agentmemory`, created at timestamp 1783169848.
2. **Duplicate project**: `id=p_40415cbd`, slug=`agentmemory-2`, name=`agentmemory`, only has primary path `/Volumes/AI/agentmemory`, created later at timestamp 1786020787.

The original has the richer setup with both source and workspace folders, while the duplicate is bare and newer. I should remove the duplicate `p_40415cbd` entry from the SQLite DB. I'll do this carefully — delete the folders first, then the project row.

I should also check if there's a global `~/.hermes/projects.db` that might have stray rows, per the skill guidance.

</details>

**Tool call: terminal**

```json
{
  "command": "PROJDB=\"$HOME/.hermes/profiles/ai/projects.d
