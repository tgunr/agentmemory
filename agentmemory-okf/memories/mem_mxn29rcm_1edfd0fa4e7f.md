---
type: Fact
title: # List of CNC Projects

source: hermes
session_id: 20260619_114025_d26396
resour
description: # List of CNC Projects

source: hermes
session_id: 20260619_114025_d26396
resource: hermes://session/20260619_114025_d26396

# Conversation

- **Session ID:** `20260619_114025_d26396`
- **Source:** tu
resource: agentmemory://memory/mem_mxn29rcm_1edfd0fa4e7f
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/CNC/Eagle Plaque"]
timestamp: 2026-12-14T09:27:28.408Z
source: agentmemory
strength: 7
---
# Content

# List of CNC Projects

source: hermes
session_id: 20260619_114025_d26396
resource: hermes://session/20260619_114025_d26396

# Conversation

- **Session ID:** `20260619_114025_d26396`
- **Source:** tui
- **Model:** kilo-auto/balanced
- **Started:** 2026-06-19T16:41:09Z
- **Ended:** 2026-06-19T17:06:59Z
- **Messages:** 133
- **CWD:** `/Volumes/projects/CNC/Eagle Plaque`
- **Tokens:** 354 in / 16988 out
- **Est. cost:** $0.2826

---

### 👤 User — 2026-06-19T16:41:10Z

show me the projects

### 🤖 Assistant — 2026-06-19T16:41:40Z

<details><summary>Reasoning</summary>

The user wants to see the projects in the current working directory. The working directory is /Volumes/projects/cnc, so let me list the files there.

</details>

**Tool call: search_files**

```json
{
  "pattern": "*",
  "target": "files",
  "path": "/Volumes/projects/cnc"
}
```

### 🤖 Assistant — 2026-06-19T16:41:40Z

<details><summary>Reasoning</summary>

Let me get the top-level project directories to give a cleaner overview.

</details>

**Tool call: search_files**

```json
{
  "limit": 100,
  "path": "/Volumes/projects/cnc",
  "pattern": "*/",
  "target": "files"
}
```

### 🤖 Assistant — 2026-06-19T16:41:40Z

<details><summary>Reasoning</summary>

Let me just list the top-level directories to give a clean overview of the projects.

</details>

**Tool call: terminal**

```json
{
  "command": "ls -1 /Volumes/projects/cnc/ | grep -v DS_Store"
}
```

### 🤖 Assistant — 2026-06-19T16:41:40Z

<details><summary>Reasoning</summary>

I have the list of project directories. Let me present this in a clean, organized way for the user.

</details>

Here are the projects in `/Volumes/projects/cnc/`:

| Project | What's in it |
|---|---|
| **Eagle Plaque** | USPSI eagle plaque with badge designs, Aspire `.crv3d` files, SVGs, and a full set of final export images |
| **Rifle Stocks** | DLT-19 Bapty Tunisian style stock, Ruger 10-22 CQR stock, Fightlite SCR stock extension — STLs and `.crv3d` files |
| **People** | Custom pieces — looks like a portrait/silhouette project for "Alliana" and "Joe" (STL + `.crv3d` + G-code) |
| **US Coast Guard** | Coast Guard design (`.crv3d`) |
| **Texas 3 Color** | Multi-color Texas-themed piece |
| **House** | House-related project |
| **Workshop** | Workshop signage/decor |
| **SaltCircle** | Salt circle design |
| **Batten** | Batten-related project |
| **Cam Clamps** | Cam clamp designs |
| **CNC Clamps** | CNC hold-down clamp designs |
| **Etsy Downloads Mega Clamp Files** | Downloaded clamp files (likely from Etsy) |
| **Martini Time** | Fun sign or decorative piece 🍸 |
| **Oak Sign 510×190** | Oak sign designs (two `.crv` files) |
| **Open Sign** | Open/closed sign |
| **Phone Tray** | Phone charging tray or desk organizer |
| **State Tray** | State-themed tray |
| **Phone Tray** | Phone tray project |
| **routerbittray** | Router bit storage tray |
| **Rotary Test.crv3d** | Rotary axis test file |
| **317** | Likely a house number or address piece |
| **Feeds and Speeds .numbers** | Your feeds & speeds reference spreadsheet |

**22 projects** total. Most of the heavy work looks like it's in the **Eagle Plaque** (USPSI plaques with UV printing integration), **Rifle Stocks**, and the various sign/tray/clamp projects.

Want to dive into any of these? I can show you what's inside a specific project, pull up the toolpath files, or pick up where you left off on one of them.

### 👤 User — 2026-06-19T16:41:58Z

what are the hermes projects for this profile

### 🤖 Assistant — 2026-06-19T16:42:19Z

<details><summary>Reasoning</summary>

The user wants to see the Hermes agent projects/sessions associated with the CNC profile.


</details>

**Tool call: session_search**

```json
{
  "query": "project",
  "limit": 10
}
```

**Tool call: terminal**

```json
{
  "command": "ls /Volumes/projects/cnc"
}
```

### 🤖 Assistant — 2026-06-19T16:42:19Z

<details><summary>Reasoning</summary>

The user is asking about the Hermes projects for this profile — meaning the projects tracked in the projects skill's YAML registry, not the filesystem projects.


</details>

**Tool call: read_fi
