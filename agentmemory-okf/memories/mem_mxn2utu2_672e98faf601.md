---
type: Fact
title: # Set up /project-workspace-setup

source: hermes
session_id: 20260826_042520_24
description: # Set up /project-workspace-setup

source: hermes
session_id: 20260826_042520_24540e
resource: hermes://session/20260826_042520_24540e

# Conversation

- **Session ID:** `20260826_042520_24540e`
- **S
resource: agentmemory://memory/mem_mxn2utu2_672e98faf601
tags: ["okf", "okf-hermes", "hermes", "/Users/davec"]
timestamp: 2026-12-14T09:35:45.580Z
source: agentmemory
strength: 7
---
# Content

# Set up /project-workspace-setup

source: hermes
session_id: 20260826_042520_24540e
resource: hermes://session/20260826_042520_24540e

# Conversation

- **Session ID:** `20260826_042520_24540e`
- **Source:** desktop
- **Model:** tencent/hy3:free
- **Started:** 2026-08-26T09:25:21Z
- **Ended:** 2026-08-26T19:49:16Z
- **Messages:** 72
- **CWD:** `/Users/davec`
- **Tokens:** 70972 in / 70311 out

---

### 👤 User — 2026-08-26T09:25:26Z

[IMPORTANT: The user has invoked the "project-workspace-setup" skill, indicating they want you to follow its instructions. The full skill content is loaded below.]

---
name: project-workspace-setup
description: Set up a new project workspace in the active Hermes profile — projects.yaml entry, directory structure, and brief template. Originally designed for CNC but reusable for any project type; CNC-specific brief sections are included as an optional block.
version: 1.1.0
tags: [project, workspace, setup, brief, cnc]
---

# Project Workspace Setup

## When to Use
Create a new project workspace in the **active Hermes profile** before starting any work that benefits from tracked structure — cutting/toolpath design, material planning, writing, research, software, or anything else. Originally created for CNC projects (plaques, signs, furniture, hybrid UV+CNC work, etc.), but the workspace scaffolding and brief template apply to any project domain.

## Determining the Active Profile
The skill writes to the profile you are currently running under. Find it from:
- The system prompt line `Active Hermes profile: <name>` (use that value for `<PROFILE>`), OR
- The environment variable if one is exported, OR
- Default to `default` if no profile is shown.

For the rest of this skill, substitute `<PROFILE>` with that name (e.g. `cnc`, `default`, `jo`).

## Steps

### 1. Check Existing Projects AND resolve their folder BEFORE asking the user
`projects.yaml` is the canonical **project-name → folder** map for **all** project types, not just
CNC. Before asking the user "which folder is X in?", resolve it from the registry:

- Active profile first: `~/.hermes/profiles/<PROFILE>/projects.yaml`.
- If no match, scan the other profiles' `projects.yaml` for a `path:`.

If the project is registered, use its `path:` — do NOT re-prompt the user for a location they
already declared. If it is NOT registered, that is a **registry gap, not "unknown project"**:
register it (Step 2) so the next session resolves it automatically. Treating an unregistered
project as if its folder can't be known — and asking the user to re-specify it every time — is the
failure mode to avoid. (Real case: TiltPal, an iOS/Swift app at `/Users/davec/Work/TiltPal`, was
unknowable to any agent until it was added to the default profile's `projects.yaml`.)

### 2. Add to projects.yaml
Standard entry format:
```yaml
projects:
- name: <PROJECT_NAME>
  description: >
    One-line description of what this is.
  category: <plaque|sign|furniture|hybrid|functional|other|...>
  tags: [<relevant>, <tags>]
  status: active
  path: ''  # optional external path if project files live elsewhere
  notes: []
  created: '<ISO timestamp>'
  updated: '<ISO timestamp>'
project_order:
- <PROJECT_NAME>  # add to list, most recent last
```

### 3. Create Workspace Directory
For this user, the canonical project location is the Samba share **`/Volumes/projects/<PROJECT_NAME>`**
(a SEPARATE mount from `/Volumes/davec` — do not conflate the two). The home-profile subdir
`~/.hermes/profiles/<PROFILE>/workspace/` is NOT where projects live.
```bash
mkdir -p /Volumes/projects/<PROJECT_NAME>/{work,assets,deliverables,notes,archive}
```
> **Samba write rule:** the Hermes SSH terminal backend CANNOT write to `/Volumes/projects`
> (or any Samba mount) — `EPERM: Operation not permitted` even with Full Disk Access, because
> the SSH daemon's shell is a separate TCC security context from your GUI apps. To create/move/
> write there, route the command through the GUI session (see the `hermes-ssh-terminal` skill):
> `osascript -e 'tell application "iTerm" to tell current session of current window to write text "mkdir -p /Volume
