---
type: Fact
title: # cnc profile

source: hermes
session_id: 20260618_084943_38d3c4
resource: herme
description: # cnc profile

source: hermes
session_id: 20260618_084943_38d3c4
resource: hermes://session/20260618_084943_38d3c4

# Conversation

- **Session ID:** `20260618_084943_38d3c4`
- **Source:** tui
- **Mod
resource: agentmemory://memory/mem_mxn2jxvi_79ad196bb910
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes"]
timestamp: 2026-12-14T09:27:17.935Z
source: agentmemory
strength: 7
---
# Content

# cnc profile

source: hermes
session_id: 20260618_084943_38d3c4
resource: hermes://session/20260618_084943_38d3c4

# Conversation

- **Session ID:** `20260618_084943_38d3c4`
- **Source:** tui
- **Model:** kilo-auto/balanced
- **Started:** 2026-06-18T13:50:47Z
- **Ended:** 2026-07-08T11:06:21Z
- **Messages:** 16
- **CWD:** `/Users/davec/.hermes`
- **Tokens:** 48 in / 1400 out
- **Est. cost:** $0.0300

---

### 👤 User — 2026-06-18T13:50:51Z

can i create a new profile within the CLI/TUI?

### 🤖 Assistant — 2026-06-18T13:51:07Z

<details><summary>Reasoning</summary>

The user is asking whether they can create a new Hermes profile from within the CLI/TUI. This is about Hermes Agent itself, so I should load the hermes-agent skill for guidance.

</details>

**Tool call: skill_view**

```json
{
  "name": "hermes-agent"
}
```

### 🤖 Assistant — 2026-06-18T13:51:07Z

<details><summary>Reasoning</summary>

The user is asking about creating a new profile within the CLI/TUI. From the skill, I can see there's a `hermes profile create NAME` command and a `/profile` slash command. Let me give them a clear answer.

</details>

Yes! You can create a new profile from the CLI. The command is:

```bash
hermes profile create NAME
```

You've got a few options when creating one:

| Flag | What it does |
|------|--------------|
| `--clone` | Clone the current profile's config |
| `--clone-all` | Clone everything (config, skills, memory, sessions) |
| `--clone-from OTHER` | Clone from a specific profile instead of the current one |

**Examples:**

```bash
# Blank profile
hermes profile create work

# Clone your current default profile's config
hermes profile create work --clone

# Clone everything from an existing profile
hermes profile create staging --clone-all --clone-from work
```

Once created, you can:
- **Switch to it:** `hermes profile use work` (sets it as the sticky default)
- **Launch directly into it:** `hermes -p work` or `hermes --profile work`
- **Set up an alias** (shortcut wrapper script): `hermes profile alias work`
- **List all profiles:** `hermes profile list`

Inside an active session, you can check which profile you're on with the `/profile` slash command.

Each profile gets its own isolated `~/.hermes/profiles/<name>/` directory with its own config, sessions, skills, memory, and cron jobs — completely independent from your default profile.

### 👤 User — 2026-06-18T13:52:11Z

how do i see what will be cloned, config, skills, etc

### 🤖 Assistant — 2026-06-18T13:52:39Z

<details><summary>Reasoning</summary>

The user wants to know how to see what would be cloned before actually creating a profile. Let me check the profile create command more thoroughly.

</details>

**Tool call: terminal**

```json
{
  "command": "hermes profile create --help 2>&1"
}
```

### 🤖 Assistant — 2026-06-18T13:52:39Z

<details><summary>Reasoning</summary>

Now I can see exactly what --clone and --clone-all do. Let me also check the profile show command to see if it can preview what would be cloned.


</details>

**Tool call: terminal**

```json
{
  "command": "hermes profile show --help 2>&1"
}
```

### 🤖 Assistant — 2026-06-18T13:52:39Z

<details><summary>Reasoning</summary>

Let me also check if there's a dry-run flag on profile create, or if the profile show command can give a preview of what's in the current profile. Let me also look at the full profile list subcommands.

</details>

**Tool call: terminal**

```json
{
  "command": "hermes profile --help 2>&1"
}
```

### 🤖 Assistant — 2026-06-18T13:52:39Z

<details><summary>Reasoning</summary>

Based on the help output, there's no `--dry-run` or preview flag. But I can tell the user exactly what each clone flag copies:

- `--clone`: copies `config.yaml`, `.env`, `SOUL.md` (personality), and skills
- `--clone-all`: full copy of the active profile (all state, excluding per-profile history)

There's no built-in preview/dry-run, but the user can inspect the current profile's contents. Let me suggest a practical approach using `hermes profile show` to inspect what exists.


</details>

There's no `--dry-run` or previe
