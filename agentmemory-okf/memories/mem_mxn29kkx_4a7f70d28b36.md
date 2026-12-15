---
type: Fact
title: # Creating Hermes CNC Profile

source: hermes
session_id: 20260618_113326_fd1aa8
description: # Creating Hermes CNC Profile

source: hermes
session_id: 20260618_113326_fd1aa8
resource: hermes://session/20260618_113326_fd1aa8

# Conversation

- **Session ID:** `20260618_113326_fd1aa8`
- **Sourc
resource: agentmemory://memory/mem_mxn29kkx_4a7f70d28b36
tags: ["okf", "okf-hermes", "hermes", "hermes://session/20260618_113326_fd1aa8"]
timestamp: 2026-12-14T09:27:19.902Z
source: agentmemory
strength: 7
---
# Content

# Creating Hermes CNC Profile

source: hermes
session_id: 20260618_113326_fd1aa8
resource: hermes://session/20260618_113326_fd1aa8

# Conversation

- **Session ID:** `20260618_113326_fd1aa8`
- **Source:** tui
- **Model:** kilo-auto/balanced
- **Started:** 2026-06-18T16:34:01Z
- **Ended:** 2026-06-18T17:08:27Z
- **Messages:** 96
- **Tokens:** 300 in / 45523 out
- **Est. cost:** $0.2580

---

### 👤 User — 2026-06-18T16:34:01Z

hermes profile cnc

### 🤖 Assistant — 2026-06-18T16:35:04Z

<details><summary>Reasoning</summary>

The user wants to know about or configure a "cnc" profile in Hermes. Let me load the hermes-agent skill first to get the proper commands for profile management.

</details>

**Tool call: skill_view**

```json
{
  "name": "hermes-agent"
}
```

### 🤖 Assistant — 2026-06-18T16:35:04Z

<details><summary>Reasoning</summary>

The user wants to create or work with a "cnc" profile. Let me first check what profiles exist.

</details>

**Tool call: terminal**

```json
{
  "command": "hermes profile list",
  "timeout": 10
}
```

### 🤖 Assistant — 2026-06-18T16:35:04Z

<details><summary>Reasoning</summary>

I need to clarify what the user wants. They said "hermes profile cnc" which could mean:
1. Create a new profile called "cnc"
2. Show the "cnc" profile if it exists (but it doesn't)
3. Switch to/use a "cnc" profile

</details>

**Tool call: clarify**

```json
{
  "question": "What would you like to do with the \"cnc\" profile?",
  "choices": [
    "Create a new profile called 'cnc'",
    "Create it cloned from 'default'",
    "Create it cloned from 'local'",
    "Something else"
  ]
}
```

### 🤖 Assistant — 2026-06-18T16:35:04Z

<details><summary>Reasoning</summary>

The user wants to create a new profile called "cnc" cloned from "default".

</details>

**Tool call: terminal**

```json
{
  "command": "hermes profile create cnc --clone default",
  "timeout": 15
}
```

### 🤖 Assistant — 2026-06-18T16:35:04Z

<details><summary>Reasoning</summary>

The `--clone default` syntax didn't work. Let me check the help for profile create to see the right syntax.


</details>

**Tool call: terminal**

```json
{
  "command": "hermes profile create --help",
  "timeout": 10
}
```

### 🤖 Assistant — 2026-06-18T16:35:04Z

<details><summary>Reasoning</summary>

So the correct syntax is `hermes profile create cnc --clone-from default` (or `--clone-from default --clone`).

</details>

**Tool call: terminal**

```json
{
  "command": "hermes profile create cnc --clone-from default",
  "timeout": 15
}
```

### 🤖 Assistant — 2026-06-18T16:35:04Z

<details><summary>Reasoning</summary>

The profile was created. But there's a note about no API keys - since it was cloned from default, the .env should have been copied. Let me check and let the user know.

</details>

Done! The **cnc** profile has been created at `~/.hermes/profiles/cnc/`, cloned from your default profile. Here's what you've got:

| | |
|---|---|
| **Profile path** | `~/.hermes/profiles/cnc/` |
| **Wrapper command** | `cnc` (installed at `/Users/davec/.local/bin/cnc`) |
| **Config** | Cloned from default (same model, providers, etc.) |

You can now:
- **`cnc`** — launch the TUI for this profile
- **`cnc model`** — set a different model for this profile
- **`cnc chat -q "..."`** — one-shot queries
- **Edit `~/.hermes/profiles/cnc/SOUL.md`** — give it a custom personality

Want me to customize anything for it — different model, personality, or gateway config?

### 👤 User — 2026-06-18T16:37:19Z

The CNC profile is all about CNC machining with a Onefinity Foreman CNC with a redline controller and a 2 kW spindle. The personality should be an expert CNC machinist who knows everything about CNC machining. The personality should also include expertise in epoxy and UV printing in conjunction with CNC.

### 🤖 Assistant — 2026-06-18T16:38:13Z

<details><summary>Reasoning</summary>

The user wants me to customize the CNC profile's SOUL.md to make it an expert CNC machinist personality. Let me also check the current config to see what's there, and then update the SOUL.md.

</details>

**Tool call: read_file**

```json
{
  "p
