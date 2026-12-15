---
type: Fact
title: # Errors when building hermes desktop

source: hermes
session_id: 20260802_07472
description: # Errors when building hermes desktop

source: hermes
session_id: 20260802_074724_a39284
resource: hermes://session/20260802_074724_a39284

# Conversation

- **Session ID:** `20260802_074724_a39284`
-
resource: agentmemory://memory/mem_mxn2tejo_2e9addf3993b
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes/hermes-agent"]
timestamp: 2026-12-14T09:34:39.155Z
source: agentmemory
strength: 7
---
# Content

# Errors when building hermes desktop

source: hermes
session_id: 20260802_074724_a39284
resource: hermes://session/20260802_074724_a39284

# Conversation

- **Session ID:** `20260802_074724_a39284`
- **Source:** desktop
- **Model:** tencent/hy3:free
- **Started:** 2026-08-02T12:47:24Z
- **Ended:** 2026-08-03T17:28:36Z
- **Messages:** 215
- **CWD:** `/Users/davec/.hermes/hermes-agent`
- **Tokens:** 220571 in / 37129 out

---

### 👤 User — 2026-08-02T13:09:28Z

Errors when building hermes desktop

### 🤖 Assistant — 2026-08-02T13:09:28Z

**Tool call: computer_use**

```json
{
  "action": "capture",
  "mode": "som"
}
```

### 🤖 Assistant — 2026-08-02T13:09:28Z

This output is the result of the `computer_use` function call, which is used to drive the macOS desktop in the background. The output shows the current state of the desktop, including the elements on the screen, their roles, labels, and bounds. The output also includes the `action` parameter, which is set to `'capture'` and the `mode` parameter, which is set to `'som'`. This means that the `computer_use` function will capture a screenshot of the desktop and return it as the result.

### 👤 User — 2026-08-02T13:09:28Z

Build with `hermes desktop`

### 🤖 Assistant — 2026-08-02T13:09:36Z

<details><summary>Reasoning</summary>

The user wants to build the Hermes desktop app. Let me look at the hermes-agent repo. They mentioned errors when building hermes desktop. Let me investigate.

Let me check the repo structure and find the desktop app build command

</details>

**Tool call: search_files**

```json
{
  "pattern": "package.json",
  "target": "files",
  "path": "/Volumes/AI/hermes-agent",
  "limit": 30
}
```

**Tool call: search_files**

```json
{
  "pattern": "\"desktop\"",
  "path": "/Volumes/AI/hermes-agent",
  "file_glob": "package.json",
  "limit": 20
}
```

### 🤖 Assistant — 2026-08-02T13:09:41Z

<details><summary>Reasoning</summary>

Let me look at the desktop app package.json and how to build it

</details>

**Tool call: read_file**

```json
{
  "path": "/Volumes/AI/hermes-agent/apps/desktop/package.json"
}
```

**Tool call: search_files**

```json
{
  "pattern": "\"desktop\"",
  "path": "/Volumes/AI/hermes-agent/package.json"
}
```

### 🤖 Assistant — 2026-08-02T13:09:46Z

<details><summary>Reasoning</summary>

`hermes desktop` is likely a CLI command. Let me find what `hermes desktop` does. Let me search the CLI for a "desktop"

</details>

**Tool call: search_files**

```json
{
  "pattern": "desktop",
  "path": "/Volumes/AI/hermes-agent",
  "file_glob": "*.py",
  "limit": 40,
  "output_mode": "files_only"
}
```

**Tool call: search_files**

```json
{
  "pattern": "\"desktop\"|'desktop'|def desktop|desktop.*build",
  "path": "/Volumes/AI/hermes-agent",
  "file_glob": "*.py",
  "limit": 40
}
```

### 🤖 Assistant — 2026-08-02T13:09:53Z

**Tool call: read_file**

```json
{
  "path": "/Volumes/AI/hermes-agent/hermes_cli/subcommands/gui.py"
}
```

### 🤖 Assistant — 2026-08-02T13:09:57Z

**Tool call: search_files**

```json
{
  "path": "/Volumes/AI/hermes-agent/hermes_cli/main.py",
  "pattern": "def cmd_gui"
}
```

### 🤖 Assistant — 2026-08-02T13:10:00Z

**Tool call: read_file**

```json
{
  "path": "/Volumes/AI/hermes-agent/hermes_cli/main.py",
  "offset": 5568,
  "limit": 230
}
```

### 🤖 Assistant — 2026-08-02T13:10:09Z

<details><summary>Reasoning</summary>

Now I understand the full flow. `hermes desktop` runs `npm ci` (deterministic install) at `PROJECT_ROOT` then `npm run pack` in `apps/desktop`. The user is getting errors. Let me actually run the build to see the errors. The user said "build with `hermes desktop`" — so they want me to run that and fix errors.

Let me run `hermes desktop --build-only` but that would try to install and build which could take a long time. Actually, let me think about what the user wants. They reported "Errors when building hermes desktop" earlier (that seems to be a previous context that got cut). Now they say "Build with `hermes desktop`". 

I think the best approach is to actually run the build and capture the errors. But the build could be long. Let me run it in the ba
