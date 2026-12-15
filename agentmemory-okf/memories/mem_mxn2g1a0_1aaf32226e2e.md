---
type: Fact
title: # Print working directory #2

source: hermes
session_id: 20260828_130314_2620de

description: # Print working directory #2

source: hermes
session_id: 20260828_130314_2620de
resource: hermes://session/20260828_130314_2620de

# Conversation

- **Session ID:** `20260828_130314_2620de`
- **Source
resource: agentmemory://memory/mem_mxn2g1a0_1aaf32226e2e
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/epoxy"]
timestamp: 2026-12-14T09:36:43.986Z
source: agentmemory
strength: 7
---
# Content

# Print working directory #2

source: hermes
session_id: 20260828_130314_2620de
resource: hermes://session/20260828_130314_2620de

# Conversation

- **Session ID:** `20260828_130314_2620de`
- **Source:** tui
- **Model:** tencent/hy3:free
- **Started:** 2026-08-28T18:04:33Z
- **Ended:** 2026-08-29T08:33:24Z
- **Messages:** 137
- **CWD:** `/Volumes/projects/epoxy`
- **Tokens:** 174413 in / 64061 out

---

### 👤 User — 2026-08-28T18:04:33Z

pwd

### 🤖 Assistant — 2026-08-28T18:04:37Z

<details><summary>Reasoning</summary>

The user wants me to show the current working directory. Let me run

</details>

**Tool call: terminal**

```json
{
  "command": "pwd"
}
```

### 🤖 Assistant — 2026-08-28T18:04:41Z

<details><summary>Reasoning</summary>

The user just asked `pwd` and I answered. The working directory is `/Volumes/projects/CarltonCrafted`. That's a single command, nothing else to

</details>

`/Volumes/projects/CarltonCrafted`

### 👤 User — 2026-08-28T18:06:25Z

i just ran /pu Epoxy and it showed cd was suppressed, I am in the wrong folder. I went to ~/projects/Epoxy and ran hermes profile use cc then ran the /pu Epoxy, why am i in the wrong folder

### 🤖 Assistant — 2026-08-28T18:06:34Z

<details><summary>Reasoning</summary>

The user is asking about a problem with Hermes and project folders. They ran `/pu Epoxy` (which is a `projects` command - "use" likely, or "pu" is a custom command). Let me understand the situation.

The user says:
- They ran `/pu Epoxy` and it showed cd was suppressed
- They are in the wrong folder
- They went to `~/projects/Epoxy` and ran `hermes profile use cc` then ran `/pu Epoxy`
- They're asking why they're in the wrong folder

This is about Hermes project management. Let me investigate. There's a `projects` skill and `projects-use-workflow` skill. Let me load the relevant skill.

Let me first understand the `/pu` command. It's likely a user-defined command for `projects use`. Let me look at the skills:
- projects: Generic per-profile project registry
- projects-use-workflow: Add or propagate the `use` command in projects.py

Let me load these skills to understand the behavior.

Actually, the user is asking a specific question about why they're in the wrong folder. There's a known issue in the memory about workspace org. Let me think about what could be happening.

The key facts:
1. `hermes profile use cc` - switches to the `cc` profile
2. `/pu Epoxy` - likely `projects use Epoxy`
3. "cd was suppressed" - this is a message from the projects system
4. They expected to be in `~/projects/Epoxy` but they're in `/Volumes/projects/CarltonCrafted`

The memory says:
- Active Hermes profile: cc
- This session reads and writes /Users/davec/.hermes/profiles/cc/
- The default profile's data lives at /Users/davec/.hermes/skills/, etc.

So the `cc` profile has its own projects registry at `/Users/davec/.hermes/profiles/cc/`. When they run `hermes profile use cc` and then `/pu Epoxy`, the projects lookup would be against the `cc` profile's projects registry.

The issue: The project `Epoxy` might be registered in the cc profile's projects registry, and its path might be `/Volumes/projects/CarltonCrafted` or some other path, NOT `~/projects/Epoxy`.

Or maybe the `projects use` command is anchored to a different profile's registry.

Wait, let me re-read. The user went to `~/projects/Epoxy`, ran `hermes profile use cc`, then ran `/pu Epoxy`. 

"cd was suppressed" - This message likely comes from the projects tool. The `/pu` command is probably a Hermes command that the projects skill provides. Let me look at the projects-use-workflow skill and the projects skill.

Let me also check the actual state. Let me investigate the projects registry.

Actually, I should load the relevant skills first since the system prompt says I must load skills that are relevant. The `projects` and `projects-use-workflow` skills are clearly relevant.

Let me load them.

Also there's the `hermes-workspace-context` skill that might be relevant for "Manage Hermes project roots, working directories".

Let me load multiple skills in parallel:
- projects
- projects-use-workflo
