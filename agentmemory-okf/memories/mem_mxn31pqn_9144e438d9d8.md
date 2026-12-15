---
type: Fact
title: # List projects

source: hermes
session_id: a9f0b22bda1a
resource: hermes://sess
description: # List projects

source: hermes
session_id: a9f0b22bda1a
resource: hermes://session/a9f0b22bda1a

# Conversation

- **Session ID:** `a9f0b22bda1a`
- **Source:** webui
- **Model:** tencent/hy3:free
- *
resource: agentmemory://memory/mem_mxn31pqn_9144e438d9d8
tags: ["okf", "okf-hermes", "hermes", "hermes://session/a9f0b22bda1a"]
timestamp: 2026-12-14T09:41:05.043Z
source: agentmemory
strength: 7
---
# Content

# List projects

source: hermes
session_id: a9f0b22bda1a
resource: hermes://session/a9f0b22bda1a

# Conversation

- **Session ID:** `a9f0b22bda1a`
- **Source:** webui
- **Model:** tencent/hy3:free
- **Started:** 2026-07-30T23:47:25Z
- **Messages:** 78
- **Tokens:** 110837 in / 15269 out

---

### 👤 User — 2026-07-30T23:47:25Z

/projects list

### 🤖 Assistant — 2026-07-30T23:47:35Z

<details><summary>Reasoning</summary>

The user typed "/projects list". This is a command related to the projects feature. Let me think about how to handle this.

The projects feature is mentioned in the available skills: `productivity/projects` - "Project registry for the Hermes Desktop sidebar (SQLite...)". Also the AGENTS.md mentions project context.

The user is asking to list projects. This appears to be a Hermes command. Let me look at the projects skill to understand how to handle it. But wait — the workspace is /Volumes/AI/agentmemory and this is the agentmemory project context, not Hermes itself. But the command "/projects list" seems like a Hermes projects feature.

Actually, let me reconsider. The user typed "/projects list" — this could be a slash command. The system prompt mentions a `projects` skill in productivity category. Let me load that skill to understand what it does and how to invoke it.

Let me look at the projects

</details>

**Tool call: skill_view**

```json
{
  "name": "productivity/projects"
}
```

### 🤖 Assistant — 2026-07-30T23:47:41Z

<details><summary>Reasoning</summary>

The user typed `/projects list`. This is a slash command that routes to the projects skill. The skill says to use the projects.py script. The current profile is `ai`, so the registry is at `~/.hermes/profiles/ai/projects.yaml`. Let me run the list command.

Let me set the env vars and run the list

</details>

**Tool call: terminal**

```json
{
  "command": "export HERMES_PROFILE=ai && export HERMES_PROJECT_FILE=~/.hermes/profiles/ai/projects.yaml && python3 ~/.hermes/skills/productivity/projects/scripts/projects.py list",
  "workdir": "/Volumes/AI/agentmemory"
}
```

### 🤖 Assistant — 2026-07-30T23:47:48Z

<details><summary>Reasoning</summary>

The skill says the script is at `~/.hermes/skills/productivity/projects/scripts/projects.py` but it doesn't exist there. The skill_dir reported was `/Users/davec/.hermes/profiles/ai/skills/productivity/projects`. Let me find the actual script

</details>

**Tool call: search_files**

```json
{
  "pattern": "projects.py",
  "target": "files",
  "path": "/Users/davec/.hermes"
}
```

**Tool call: terminal**

```json
{
  "command": "ls ~/.hermes/profiles/ai/skills/productivity/projects/ 2>/dev/null; echo \"---\"; ls ~/.hermes/profiles/ai/skills/productivity/projects/scripts/ 2>/dev/null"
}
```

### 🤖 Assistant — 2026-07-30T23:47:56Z

<details><summary>Reasoning</summary>

The scripts/projects.py exists there. But the search_files found nothing? Odd. Let me check the actual path. The skill says `~/.hermes/profiles/ai/skills/productivity/projects/scripts/projects.py` but the error used `/Users/davec/.hermes/skills/productivity/projects/scripts/projects.py` — that's the default (non-profile) path. The skill_dir reported was `/Users/davec/.hermes/profiles/ai/skills/productivity/projects`. So the correct path should be that. Let me run it.</parameter>
</invoke>

</details>

**Tool call: terminal**

```json
{
  "command": "export HERMES_PROFILE=ai && export HERMES_PROJECT_FILE=~/.hermes/profiles/ai/projects.yaml && python3 ~/.hermes/profiles/ai/skills/productivity/projects/scripts/projects.py list",
  "workdir": "/Volumes/AI/agentmemory"
}
```

### 🤖 Assistant — 2026-07-30T23:48:03Z

Here are the projects in the **`ai`** profile registry (8 active):

| Name | Status | Category | Description |
|------|--------|----------|-------------|
| AI/AgentMemory | active | ai | AgentMemory service: session observation storage… |
| AI/Comfy | active | ai | ComfyUI workflows, image generation, local Stable… |
| AI/EXO | active | ai | EXO distributed inference cluster: setup, deploy… |
| AI/Hermes | active | ai | Hermes Agent s
