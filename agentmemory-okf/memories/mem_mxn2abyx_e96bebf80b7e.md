---
type: Fact
title: # Eufy Bed Jig For Coin Blanks

source: hermes
session_id: 20260624_130429_d9b33
description: # Eufy Bed Jig For Coin Blanks

source: hermes
session_id: 20260624_130429_d9b337
resource: hermes://session/20260624_130429_d9b337

# Conversation

- **Session ID:** `20260624_130429_d9b337`
- **Sour
resource: agentmemory://memory/mem_mxn2abyx_e96bebf80b7e
tags: ["okf", "okf-hermes", "hermes", "/Volumes/davec"]
timestamp: 2026-12-14T09:28:05.930Z
source: agentmemory
strength: 7
---
# Content

# Eufy Bed Jig For Coin Blanks

source: hermes
session_id: 20260624_130429_d9b337
resource: hermes://session/20260624_130429_d9b337

# Conversation

- **Session ID:** `20260624_130429_d9b337`
- **Source:** tui
- **Model:** kilo-auto/balanced
- **Started:** 2026-06-24T18:04:31Z
- **Ended:** 2026-07-04T10:00:50Z
- **Messages:** 132
- **CWD:** `/Volumes/davec`
- **Tokens:** 366 in / 56112 out
- **Est. cost:** $0.3839

---

### 👤 User — 2026-06-24T18:04:31Z

Create project "Eufy Bed Jig" and suggest a category. The project goal is to create a jig for holding 40mm coin blanks for printing that will not require a camera snapshot. There will be two jigs, one for the mini bed and one for the standard bed. Both will be printed on a Prsua XL 3D printer.

### 🤖 Assistant — 2026-06-24T18:05:03Z

<details><summary>Reasoning</summary>

The user wants me to create a project called "Eufy Bed Jig" and suggest a category. Let me check what project management tools are available. I have a `projects` skill that seems relevant. Let me load it first to understand the workflow.

Also, this relates to their UV printing workflow - making jigs for holding 40mm coin blanks on their UV printer beds (mini and standard). The jigs will be 3D printed on a Prusa XL.

Let me load the projects skill to see how to create projects properly.


</details>

**Tool call: skill_view**

```json
{
  "name": "projects"
}
```

### 🤖 Assistant — 2026-06-24T18:05:03Z

<details><summary>Reasoning</summary>

Now I need to create the project. Let me think about what category to suggest. This is about 3D printing jigs for UV printing workflow - specifically for holding coin blanks on the printer beds. The categories I see in use include things like "cnc", "furniture", etc. 

Given the context:
- This is related to the UV printing workflow
- It's about 3D printing (on a Prusa XL)
- It's about creating a jig/fixture for the UV printer

I'd suggest category "uv-printing" since it's related to their UV print workflow, or "3d-printing" since it's about 3D printed jigs, or "tooling" since these are workholding tools. 

I think "tooling" is the best fit - these are fixtures/jigs used to hold parts during a manufacturing process (UV printing). It's the most accurate category for a workholding solution.

Let me create the project. I should use the projects script. The user is on the `cc` profile.

Let me first run the create command.

</details>

**Tool call: terminal**

```json
{
  "command": "python3 ~/.hermes/skills/productivity/projects/scripts/projects.py create \"Eufy Bed Jig\" -d \"3D-printed jigs for holding 40mm coin blanks on UV printer beds (mini & standard) — eliminates camera snapshot requirement. Printed on Prusa XL.\" -c tooling -t uv-printing,3d-printing,jig,coin-blanks,prusa-xl"
}
```

### 🤖 Assistant — 2026-06-24T18:05:03Z

<details><summary>Reasoning</summary>

The project was created. Now I should explain the category choice and confirm what was created. Let me also verify it shows up correctly.

</details>

Project **Eufy Bed Jig** is created.

I suggested category **`tooling`** — here's why:

| Category | Why it fits or doesn't |
|----------|----------------------|
| **tooling** ✅ | These are workholding fixtures — jigs that position and secure parts (coin blanks) for a manufacturing process (UV printing). This is exactly what "tooling" means in a production context. |
| `3d-printing` | The jigs *are* 3D printed, but that's the fabrication method, not what they *are*. |
| `uv-printing` | They support the UV workflow, but the project is specifically about the physical jig design/print, not print settings or workflows. |

If you'd prefer a different category I can update it. Tags include `uv-printing`, `3d-printing`, `jig`, `coin-blanks`, and `prusa-xl` for searchability.

Want me to scaffold a workspace folder for this project (with a `notes/brief.md` capturing the specs — 40mm blanks, two bed sizes, no-camera constraint, Prusa XL material choices, etc.)?

### 👤 User — 2026-06-24T18:06:57Z

Good category, where should project be located? In projects/3D or projects/UV?

### 🤖 Assistant — 2026-06-2
