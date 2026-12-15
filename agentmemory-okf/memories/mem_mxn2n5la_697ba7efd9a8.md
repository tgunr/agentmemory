---
type: Fact
title: # Copied Missing Skills to Default Skills Directory

source: hermes
session_id: 
description: # Copied Missing Skills to Default Skills Directory

source: hermes
session_id: 20260705_062230_5d73e1
resource: hermes://session/20260705_062230_5d73e1

# Conversation

- **Session ID:** `20260705_06
resource: agentmemory://memory/mem_mxn2n5la_697ba7efd9a8
tags: ["okf", "okf-hermes", "hermes", "hermes://session/20260705_062230_5d73e1"]
timestamp: 2026-12-14T09:29:47.181Z
source: agentmemory
strength: 7
---
# Content

# Copied Missing Skills to Default Skills Directory

source: hermes
session_id: 20260705_062230_5d73e1
resource: hermes://session/20260705_062230_5d73e1

# Conversation

- **Session ID:** `20260705_062230_5d73e1`
- **Source:** cli
- **Model:** kilo-auto/efficient
- **Started:** 2026-07-05T11:22:30Z
- **Ended:** 2026-10-03T17:53:34Z
- **Messages:** 94
- **Tokens:** 141514 in / 19346 out
- **Est. cost:** $0.2010

---

### 👤 User — 2026-07-05T11:23:56Z

copy any skills in this profile that are missing in the default skills to the default skills

### 🤖 Assistant — 2026-07-05T11:24:04Z

<details><summary>Reasoning</summary>

The user wants me to copy skills from the current profile (ai) that are missing in the default profile's skills directory. Let me first understand the directory structure:

- Current profile skills: `~/.hermes/profiles/ai/skills/` (since active profile is `ai`)
- Default profile skills: `~/.hermes/skills/` (the default profile's location)

Let me list both directories to compare.

</details>

**Tool call: terminal**

```json
{
  "command": "ls ~/.hermes/profiles/ai/skills/ 2>/dev/null | sort"
}
```

**Tool call: terminal**

```json
{
  "command": "ls ~/.hermes/skills/ 2>/dev/null | sort"
}
```

### 🤖 Assistant — 2026-07-05T11:24:12Z

<details><summary>Reasoning</summary>


I see the skills in the ai profile and the default skills. Let me find which skills are in the ai profile but missing in the default profile.

Skills in ai profile:
- apple
- autonomous-ai-agents
- computer-use
- creative
- data-science
- diy
- dogfood
- email
- github
- media
- mlops
- note-taking
- productivity
- research
- smart-home
- social-media
- software-development
- yuanbao

Skills in default profile:
- apple
- autonomous-ai-agents
- computer-use
- creative
- data-science
- diagramming
- domain
- email
- gaming
- gifs
- github
- image-generation
- inference-sh
- mcp
- media
- mlops
- name-assistant
- note-taking
- productivity
- project-name-master
- rare
- research
- smart-home
- social-media
- software-development

Skills in ai profile but missing in default:
- yuanbao

Let me verify this and then copy the skill.

</details>

**Tool call: shell**

```json
{}
```

### 🤖 Assistant — 2026-07-05T11:24:12Z

<details><summary>Reasoning</summary>

Let me use terminal to compare the skills directories.

</details>

**Tool call: terminal**

```json
{
  "command": "diff <(ls ~/.hermes/profiles/ai/skills/ 2>/dev/null | sort) <(ls ~/.hermes/skills/ 2>/dev/null | sort)"
}
```

### 🤖 Assistant — 2026-07-05T11:24:18Z

<details><summary>Reasoning</summary>


Let me analyze the diff:
- Missing in default (ai profile has): `diy`, `dogfood`, `yuanbao`
- Extra in default (not in ai profile): `diagramming`, `domain`, `gaming`, `gifs`, `image-generation`, `inference-sh`, `mcp`, `name-assistant`, `project-name-master`, `rare`

So I need to copy `diy`, `dogfood`, and `yuanbao` from the ai profile to the default skills directory.

Let me first check if these directories exist in the ai profile and get their SKILL.md content.

</details>

**Tool call: read_file**

```json
{
  "path": "/Users/davec/.hermes/profiles/ai/skills/diy/SKILL.md"
}
```

### 🤖 Assistant — 2026-07-05T11:24:21Z

**Tool call: read_file**

```json
{}
```

### 🤖 Assistant — 2026-07-05T11:24:23Z

**Tool call: read_file**

```json
{
  "path": "/Users/davec/.hermes/profiles/ai/skills/dogfood/SKILL.md"
}
```

### 🤖 Assistant — 2026-07-05T11:24:25Z

<details><summary>Reasoning</summary>

Now let me read the yuanbao skill:

</details>

**Tool call: read_file**

```json
{
  "path": "/Users/davec/.hermes/profiles/ai/skills/yuanbao/SKILL.md"
}
```

### 🤖 Assistant — 2026-07-05T11:24:31Z

<details><summary>Reasoning</summary>


Now I need to copy these three skills (diy, dogfood, yuanbao) to the default skills directory. Let me use the skill_manage tool to do this. First, let me check if there are any other files in these skill directories that need to be copied.

</details>

**Tool call: shell**

```json
{
  "command": "ls -la ~/.hermes/profiles/ai/skills/diy/"
}
```

### 🤖 Assistant — 2026-07-05T11:24:31Z

<details><summary>Reasoning</summary>



