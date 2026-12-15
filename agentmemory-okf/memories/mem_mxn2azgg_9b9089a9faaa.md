---
type: Fact
title: # Moving Hermes Data To Samba Server

source: hermes
session_id: 20260702_114845
description: # Moving Hermes Data To Samba Server

source: hermes
session_id: 20260702_114845_b0441d
resource: hermes://session/20260702_114845_b0441d

# Conversation

- **Session ID:** `20260702_114845_b0441d`
- 
resource: agentmemory://memory/mem_mxn2azgg_9b9089a9faaa
tags: ["okf", "okf-hermes", "hermes", "/Volumes/davec"]
timestamp: 2026-12-14T09:29:07.287Z
source: agentmemory
strength: 7
---
# Content

# Moving Hermes Data To Samba Server

source: hermes
session_id: 20260702_114845_b0441d
resource: hermes://session/20260702_114845_b0441d

# Conversation

- **Session ID:** `20260702_114845_b0441d`
- **Source:** tui
- **Model:** kilo-auto/efficient
- **Started:** 2026-07-02T16:48:47Z
- **Ended:** 2026-08-26T19:22:16Z
- **Messages:** 886
- **CWD:** `/Volumes/davec`
- **Tokens:** 1204138 in / 55743 out
- **Est. cost:** $1.4695

---

### 👤 User — 2026-07-02T16:48:48Z

The ~.hermes folder is getting huge and I'm just getting started with Hermes. I would desire that the data be located in a different location.February is something that is backed up. Can I reorganize and put the.Hermes onto my Debian Samba server?

### 🤖 Assistant — 2026-07-02T16:48:57Z

<details><summary>Reasoning</summary>

The user wants to move their ~/.hermes folder to their Debian Samba server and have it backed up. Let me load the relevant skill first, and also check how Hermes handles configuration paths.

Let me think about this:

1. First, let me load the hermes-agent skill to see if there's documentation about moving the Hermes data directory
2. Also check the hermes-workspace-context skill since it might cover workspace roots

The user says "February is something that is backed up" - they probably mean "~/.hermes" or their home folder is backed up.

They want to put ~/.hermes on a Samba (SMB) mount.

Let me load the relevant skills first.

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

### 🤖 Assistant — 2026-07-02T16:49:16Z

<details><summary>Reasoning</summary>

The user wants to relocate their `~/.hermes` directory to a Samba share on a Debian server (probably something like "February" is the name of the backup/device?). They want to know if they can reorganize and put `.hermes` on a Debian Samba server.

We need provide guidance. Need check docs authoritative for Hermes. Already loaded skill. The skill references key paths and config. It mentions `HERMES_HOME` maybe env var. Let's search docs for HERMES_HOME. The skill says `$HERMES_HOME/skills/`. It references `get_hermes_home()`. We should search online or use web extract to confirm environment variable. We can also inspect local config? We can ask terminal to check `hermes config env-path` etc.

Need answer: Yes, you can move `~/.hermes` data to a different location by setting `HERMES_HOME` environment variable. Hermes uses `HERMES_HOME` to determine its data directory; default is `~/.hermes`. If you mount the Samba share and set `HERMES_HOME` to that path before launching Hermes, it will use it. But there are caveats: performance (SQLite `state.db`, session store), latency, file locking, reliability, backup/permissions, secrets in `.env`, multiple machines, macOS metadata, etc. Samba over network can be okay but may introduce latency and potential corruption if connection drops. SQLite over SMB is not recommended for concurrent access; with a single client it's generally okay but can have locking issues. Also if you run Hermes on multiple machines, sharing `state.db` concurrently is unsafe.

Need to verify exact environment variable. Let's search web for HERMES_HOME hermes-agent docs. Use web_search.

</details>

**Tool call: web_search**

```json
{
  "query": "Hermes Agent HERMES_HOME environment variable data directory"
}
```

**Tool call: terminal**

```json
{
  "command": "hermes config path && hermes config env-path && echo \"HERMES_HOME=${HERMES_HOME}\" && echo \"HOME=$HOME\" && ls -ld ~/.hermes",
  "timeout": 30
}
```

### 🤖 Assistant — 2026-07-02T16:49:45Z

<details><summary>Reasoning</summary>

Yes, you can move Hermes’s data directory off your Mac and onto your Debian Samba server. The supported mechanism is the `HERMES_HOME` environment variable, which controls where all Hermes state lives (`config.yaml`, `.env`, `state.db`, sessions, skills, memory, logs, cron jobs, etc.).

However, since you said you’re “just getting started” and the folder is already huge, I want to flag the practical risks before you do th
