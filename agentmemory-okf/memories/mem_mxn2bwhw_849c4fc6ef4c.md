---
type: Fact
title: # Locating Hermes Terminal Backend Settings

source: hermes
session_id: 20260708
description: # Locating Hermes Terminal Backend Settings

source: hermes
session_id: 20260708_051015_c56e6c
resource: hermes://session/20260708_051015_c56e6c

# Conversation

- **Session ID:** `20260708_051015_c56
resource: agentmemory://memory/mem_mxn2bwhw_849c4fc6ef4c
tags: ["okf", "okf-hermes", "hermes", "/Users/davec"]
timestamp: 2026-12-14T09:30:25.129Z
source: agentmemory
strength: 7
---
# Content

# Locating Hermes Terminal Backend Settings

source: hermes
session_id: 20260708_051015_c56e6c
resource: hermes://session/20260708_051015_c56e6c

# Conversation

- **Session ID:** `20260708_051015_c56e6c`
- **Source:** tui
- **Model:** kilo-auto/balanced
- **Started:** 2026-07-08T10:10:18Z
- **Ended:** 2026-08-26T17:29:28Z
- **Messages:** 10
- **CWD:** `/Users/davec`
- **Tokens:** 30 in / 975 out
- **Est. cost:** $0.0242

---

### 👤 User — 2026-07-08T10:10:18Z

where is settings -> backend

### 🤖 Assistant — 2026-07-08T10:10:45Z

<details><summary>Reasoning</summary>

The user is asking about where to find "settings -> backend" - they're likely looking for a settings or backend configuration in Hermes Agent. Let me load the hermes-agent skill first since this is about Hermes itself.


</details>

**Tool call: skill_view**

```json
{
  "name": "hermes-agent"
}
```

### 🤖 Assistant — 2026-07-08T10:10:45Z

<details><summary>Reasoning</summary>

The user is asking where to find "settings -> backend" in Hermes. They're likely looking for the terminal backend configuration. Let me check the config to show them what's currently set.

In Hermes, the backend setting is under `terminal.backend` in config.yaml. This controls where commands run: local, Docker, SSH, Modal, etc.

The user is in the Hermes desktop GUI app. They might be looking for a GUI settings menu. Let me clarify — there's no GUI "Settings -> Backend" menu. The settings are in config.yaml, editable via `hermes config edit` or set via `hermes config set terminal.backend <value>`.


</details>

**Tool call: terminal**

```json
{
  "command": "grep -A2 '^terminal:' ~/.hermes/profiles/cc/config.yaml 2>/dev/null || grep -A2 '^terminal:' ~/.hermes/config.yaml"
}
```

### 🤖 Assistant — 2026-07-08T10:10:45Z

<details><summary>Reasoning</summary>

Found it. Let me give the user a clear answer.

</details>

Your current terminal backend is **`local`**. Here's how to find and change it:

### To view/edit settings:

| Method | How |
|--------|-----|
| **CLI** | `hermes config edit` — opens `config.yaml` in your editor |
| **CLI one-liner** | `hermes config set terminal.backend <value>` |
| **Setup wizard** | `hermes setup terminal` — interactive walkthrough |
| **Direct file** | `~/.hermes/profiles/cc/config.yaml` (your profile's config) |

### Available backend options:
- **`local`** — runs commands directly on your Mac (what you have now)
- **`docker`** — runs commands inside a Docker container
- **`ssh`** — runs commands on a remote machine via SSH
- **`modal`** — runs commands on Modal cloud
- **`daytona`** — Daytona workspace backend
- **`managed_modal`** — managed Modal backend

Were you looking for something specific — like switching to a Docker or remote backend?

### 👤 User — 2026-07-08T10:11:59Z

trying to add a project I get
Update the Hermes backend to create projects — your backend is
older than this desktop app (Settings → Updates → Backend).

### 🤖 Assistant — 2026-07-08T10:12:10Z

<details><summary>Reasoning</summary>

The user is seeing an error message in the Hermes desktop app GUI that says they need to update the backend. The message mentions "Settings → Updates → Backend" which is a GUI path in the desktop app, not a CLI path. This is about updating the Hermes Agent backend to a newer version that supports the "projects" feature in the desktop GUI.

Let me check what version they're on and guide them to update.

</details>

**Tool call: terminal**

```json
{
  "command": "hermes --version 2>/dev/null || echo \"hermes not in PATH\""
}
```

### 🤖 Assistant — 2026-07-08T10:12:10Z

<details><summary>Reasoning</summary>

The version output shows there's an update available - 3046 commits behind. The user needs to update the backend. Let me check what's available.

</details>

That's the issue — you're **3,046 commits behind**. The Projects feature was added in a newer version. Try updating:

```bash
hermes update
```

Or if that doesn't work (the desktop app may need a matching backend version):

```bash
uv pip install --upgrade hermes-agent
```

Then **restart the desktop app** so it picks up the new backend.
