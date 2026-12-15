---
type: Fact
title: # Installing Exo on Mac and Pro.local

source: hermes
session_id: 20260701_04020
description: # Installing Exo on Mac and Pro.local

source: hermes
session_id: 20260701_040209_4ee2de
resource: hermes://session/20260701_040209_4ee2de

# Conversation

- **Session ID:** `20260701_040209_4ee2de`
-
resource: agentmemory://memory/mem_mxn2aqp0_8cb1ac550985
tags: ["okf", "okf-hermes", "hermes", "/Volumes/davec"]
timestamp: 2026-12-14T09:28:52.433Z
source: agentmemory
strength: 7
---
# Content

# Installing Exo on Mac and Pro.local

source: hermes
session_id: 20260701_040209_4ee2de
resource: hermes://session/20260701_040209_4ee2de

# Conversation

- **Session ID:** `20260701_040209_4ee2de`
- **Source:** tui
- **Model:** kilo-auto/efficient
- **Started:** 2026-07-01T09:02:12Z
- **Ended:** 2026-08-26T19:22:16Z
- **Messages:** 892
- **CWD:** `/Volumes/davec`
- **Tokens:** 686068 in / 94020 out
- **Est. cost:** $2.3315

---

### 👤 User — 2026-07-01T09:02:12Z

Need to get exo running on this mac and on pro.local. You can access the pro macbook using `ssh pro.local`

### 👤 User — 2026-07-01T09:02:12Z

Need to get exo running on this mac and on pro.local. You can access the pro macbook using `ssh pro.local`

### 🤖 Assistant — 2026-07-01T09:02:21Z

<details><summary>Reasoning</summary>

The user wants to get EXO running on their Mac and on pro.local. Let me first search for what EXO is to understand what we're working with.

</details>

**Tool call: web_search**

```json
{
  "query": "EXO AI distributed inference macOS github"
}
```

**Tool call: web_search**

```json
{
  "query": "exo-project exo github distributed AI cluster"
}
```

### 🤖 Assistant — 2026-07-01T09:02:21Z

<details><summary>Reasoning</summary>

The user wants to get EXO running on their Mac and on pro.local. Let me first search for what EXO is to understand what we're working with.

</details>

**Tool call: web_search**

```json
{
  "query": "EXO AI distributed inference macOS github"
}
```

**Tool call: web_search**

```json
{
  "query": "exo-project exo github distributed AI cluster"
}
```

### 🤖 Assistant — 2026-07-01T09:02:28Z

<details><summary>Reasoning</summary>

Let me gather the necessary information about your Mac and the Pro MacBook to set up EXO effectively.

</details>

**Tool call: terminal**

```json
{
  "command": "uname -m && sw_vers && python3 --version && pip3 --version"
}
```

**Tool call: terminal**

```json
{
  "command": "ssh pro.local \"uname -m && sw_vers && python3 --version && pip3 --version\""
}
```

### 🤖 Assistant — 2026-07-01T09:02:49Z

<details><summary>Reasoning</summary>

Both machines are Apple Silicon (arm64) running macOS 26.3.1. 

This Mac has Python 3.13.2 available. pro.local has Python 3.9.6 (the system python from Xcode beta).

EXO requires Python 3.10+, so pro.local needs a newer Python. Let me check if pyenv or homebrew is available on pro.local, and also look at EXO's installation instructions more carefully.

Let me:
1. Check if there's a newer Python on pro.local (maybe via brew or pyenv)
2. Install EXO on both machines

EXO should be installable via `pip install exo` or from source. Let me check the GitHub README for exact instructions.


</details>

**Tool call: terminal**

```json
{
  "command": "ssh pro.local \"python3.11 --version 2>&1; python3.10 --version 2>&1; python3.12 --version 2>&1; python3.13 --version 2>&1\""
}
```

**Tool call: terminal**

```json
{
  "command": "ssh pro.local \"brew --version 2>&1; which pyenv 2>&1; uv --version 2>&1; pipx --version 2>&1\""
}
```

**Tool call: web_extract**

```json
{
  "urls": [
    "https://github.com/exo-explore/exo"
  ]
}
```

### 🤖 Assistant — 2026-07-01T09:03:02Z

<details><summary>Reasoning</summary>

...


</details>

**Tool call: terminal**

```json
{
  "command": "ssh pro.local '/bin/bash -c \"$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)\"' ",
  "timeout": 300,
  "background": true,
  "notify_on_complete": true
}
```

### 🤖 Assistant — 2026-07-01T09:03:16Z

<details><summary>Reasoning</summary>

The user just said “Tool results provided.” — that’s an acknowledgement. They’re waiting for me to proceed with the EXO install.

I started Homebrew install on pro.local in background mode with notify_on_complete=true. The process hasn’t finished yet (no notification came in). I should check on it, or wait. Since it’s a long-running install, I should probably poll or just wait for the notification.

Let me check the process status to see if it completed or is still running.


</details>

**Tool call: process**

```json
{
  "action": "log",
  "limit": 50,
  "sessi
