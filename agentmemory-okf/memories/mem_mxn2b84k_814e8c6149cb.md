---
type: Fact
title: # Active projects in cc profile

source: hermes
session_id: 20260704_112825_bf09
description: # Active projects in cc profile

source: hermes
session_id: 20260704_112825_bf090c
resource: hermes://session/20260704_112825_bf090c

# Conversation

- **Session ID:** `20260704_112825_bf090c`
- **Sou
resource: agentmemory://memory/mem_mxn2b84k_814e8c6149cb
tags: ["okf", "okf-hermes", "hermes", "/Users/davec"]
timestamp: 2026-12-14T09:29:31.735Z
source: agentmemory
strength: 7
---
# Content

# Active projects in cc profile

source: hermes
session_id: 20260704_112825_bf090c
resource: hermes://session/20260704_112825_bf090c

# Conversation

- **Session ID:** `20260704_112825_bf090c`
- **Source:** tui
- **Model:** kilo-auto/balanced
- **Started:** 2026-07-04T16:28:27Z
- **Ended:** 2026-07-04T18:04:26Z
- **Messages:** 13
- **CWD:** `/Users/davec`
- **Tokens:** 36 in / 1657 out
- **Est. cost:** $0.0325

---

### 👤 User — 2026-07-04T16:28:27Z

projects in cc profile

### 🤖 Assistant — 2026-07-04T16:28:33Z

<details><summary>Reasoning</summary>

The user wants to see the "projects" skill for the cc profile. Let me check if there's a relevant skill.

</details>

**Tool call: skill_view**

```json
{
  "name": "projects"
}
```

### 🤖 Assistant — 2026-07-04T16:28:37Z

<details><summary>Reasoning</summary>

The user wants to see their projects in the cc profile. I'll run the projects list command against the cc profile's projects.yaml.


</details>

**Tool call: terminal**

```json
{
  "command": "python3 ~/.hermes/skills/productivity/projects/scripts/projects.py list 2>/dev/null || HERMES_PROFILE=cc python3 ~/.hermes/skills/productivity/projects/scripts/projects.py list"
}
```

### 🤖 Assistant — 2026-07-04T16:28:45Z

<details><summary>Reasoning</summary>

The user asked to see projects in the cc profile. I have the data. Let me present it nicely.

</details>

You have **8 active projects** in your **cc** profile:

| Project | Category | Description |
|---------|----------|-------------|
| Amsler Grid | Etsy | UV print project related to Amsler Grid |
| Applying Sticker | UV | Guide/reference for applying stickers/decals via UV |
| Carlton Crafted | cc | Carlton Crafted business — CNC, 3D printing, laser |
| Eufy Bed Jig | tooling | 3D-printed jigs for holding 40mm coin blanks on UV |
| Eufy Coin Jig | 3d | Coin blank jigs for UV printer beds |
| INIA | UV | UV print a coin for the INIA organization |
| Love State | uv | Love State themed UV print project |
| UV Coins | uv | UV direct-to-coin printing: custom printed challenges |

All projects are currently **active** (none paused, completed, or archived). Registry lives at `~/.hermes/profiles/cc/projects.yaml`. Want to do anything with these — create a new project, add notes, or view details on any of them?

### 👤 User — 2026-07-04T16:29:25Z

How do start a session within a project in hermes desktop

### 🤖 Assistant — 2026-07-04T16:29:30Z

<details><summary>Reasoning</summary>

The user is asking about how to start a session within a project in the Hermes Desktop app. This is about Hermes itself — its features, UI, and workflows. Let me load the hermes-agent skill for guidance, and also check if the hermes-workspace-context skill is relevant.

</details>

**Tool call: skill_view**

```json
{
  "name": "hermes-agent"
}
```

**Tool call: skill_view**

```json
{
  "name": "hermes-workspace-context"
}
```

### 🤖 Assistant — 2026-07-04T16:29:43Z

<details><summary>Reasoning</summary>

Now I have the full picture. The user is asking how to start a session within a project in Hermes Desktop. Let me look at what I know about the Desktop app and how projects tie into sessions.

The key points are:

1. **Hermes Desktop** is the GUI app — it uses `hermes desktop --cwd <path>` at launch time to set the working directory for new sessions.

2. **Projects** (via the `projects` skill) are registered in `projects.yaml` with a `path` field pointing to a workspace folder.

3. The `project_create` and `project_switch` tools exist in Hermes Desktop — these are the native way to create/switch projects in the desktop app. These work differently from the CLI `projects.py` script in the `projects` skill.

4. Looking at the tools available, there are three desktop-specific project tools:
   - `project_create` — Create a desktop Project (named workspace) and switch this chat into it
   - `project_list` — List desktop Projects and which one is active  
   - `project_switch` — Switch chat into an existing Project by name/slug/id, moves workspace

So in Hermes Desktop, there are native project workspaces (using `project_*` tools) that 
