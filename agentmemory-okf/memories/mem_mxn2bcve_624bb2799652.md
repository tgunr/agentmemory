---
type: Fact
title: # Overview of Registered CNC Projects

source: hermes
session_id: 20260705_07360
description: # Overview of Registered CNC Projects

source: hermes
session_id: 20260705_073606_7d8119
resource: hermes://session/20260705_073606_7d8119

# Conversation

- **Session ID:** `20260705_073606_7d8119`
-
resource: agentmemory://memory/mem_mxn2bcve_624bb2799652
tags: ["okf", "okf-hermes", "hermes", "/Volumes/davec"]
timestamp: 2026-12-14T09:29:51.804Z
source: agentmemory
strength: 7
---
# Content

# Overview of Registered CNC Projects

source: hermes
session_id: 20260705_073606_7d8119
resource: hermes://session/20260705_073606_7d8119

# Conversation

- **Session ID:** `20260705_073606_7d8119`
- **Source:** tui
- **Model:** kilo-auto/efficient
- **Started:** 2026-07-05T12:36:07Z
- **Ended:** 2026-07-05T12:54:31Z
- **Messages:** 12
- **CWD:** `/Volumes/davec`
- **Tokens:** 59288 in / 1551 out
- **Est. cost:** $0.0476

---

### 👤 User — 2026-07-05T12:36:08Z

projects

### 🤖 Assistant — 2026-07-05T12:36:24Z

<details><summary>Reasoning</summary>

The user just typed "projects". Let me figure out what they're asking about:

1. They might want to see what projects exist in the Hermes Projects system (the named workspaces I manage with project_list).
2. They might be asking about the `projects` skill (which I see in skills_list under productivity category).
3. They might want a list of physical CNC projects they're working on.

Given the brevity and the context (I'm in the CNC profile, and there's a `projects` skill visible in the skill list), the most likely intent is calling the projects skill to see a list or manage projects. But actually the skill description says "Intelligently organizes your files and folders across you..." - wait, that's `file-organizer` listed twice. The `projects` skill doesn't have a description shown in my context here — let me re-read:

Looking at skills list again:
```
  productivity:
    - file-organizer: Intelligently organizes...
    - hermes-platform-concepts: ...
    - productivity-tools: ...
```

I don't see `projects` listed in the productivity category in this output! Let me re-read... 

Actually looking at the available_skills list:
- cnc: (8 skills)
- computer-use: (1)
- creative: (1 — visual-design)
- productivity: (3 — file-organizer, hermes-platform-concepts, productivity-tools)
- rare: (5)
- research: (1)
- software-development: (1)

I don't see a `projects` skill. My memory mentions it lives in the default profile but is used by all profiles. Since I'm in the CNC profile, I should check — there's a `project_list` tool that shows desktop projects (named workspaces). Maybe they want to see that.

Given my memory note: "The `projects` skill lives in default profile but is used by all profiles — always use the patch/write_file tools when editing it from another profile."

The user is likely asking about the projects skill. Let me try to view it. If it exists, great. If not, I'll fall back to project_list.

I'll do both: try to view the projects skill AND list current projects.

</details>

**Tool call: skill_view**

```json
{
  "name": "projects"
}
```

**Tool call: project_list**

```json
{}
```

### 🤖 Assistant — 2026-07-05T12:36:33Z

<details><summary>Reasoning</summary>

The user typed "projects" and I tried to look up a projects skill and list projects. The skill doesn't exist and project_list had an error. Let me just do a skills list to see what's available, and maybe search sessions for what they were working on recently.

</details>

**Tool call: session_search**

```json
{
  "query": "projects workflow",
  "limit": 3
}
```

**Tool call: search_files**

```json
{
  "pattern": "*projects*",
  "target": "files",
  "path": "/Volumes/davec",
  "limit": 20
}
```

### 🤖 Assistant — 2026-07-05T12:37:44Z

<details><summary>Reasoning</summary>

The user is asking me to list their projects. The `project_list` tool errored out. Let me try again, or look at the projects from session history. From the session search, I can see:

1. There's a USPIS project registered in projects.yaml
2. There are many projects on the filesystem at `/Volumes/projects/CNC/`

Let me try the project_list tool again and also check the projects.yaml file.


</details>

**Tool call: project_list**

```json
{}
```

**Tool call: read_file**

```json
{
  "path": "/Users/davec/.hermes/profiles/cnc/projects.yaml"
}
```

**Tool call: terminal**

```json
{
  "command": "ls /Volumes/projects/CNC/ 2>/dev/null || echo \"Path not found\""
}
```

### 🤖 Assistant — 2026-07-05T12:38:01Z

Here's what I found:

## 📋 Your CNC Projects

### Registered in projects.yaml (
