---
type: Fact
title: # Hermes -p default loads ai profile

source: hermes
session_id: 20260727_155125
description: # Hermes -p default loads ai profile

source: hermes
session_id: 20260727_155125_3d9f8a
resource: hermes://session/20260727_155125_3d9f8a

# Conversation

- **Session ID:** `20260727_155125_3d9f8a`
- 
resource: agentmemory://memory/mem_mxn2dusu_4bca1cc93daa
tags: ["okf", "okf-hermes", "hermes", "hermes://session/20260727_155125_3d9f8a"]
timestamp: 2026-12-14T09:33:32.030Z
source: agentmemory
strength: 7
---
# Content

# Hermes -p default loads ai profile

source: hermes
session_id: 20260727_155125_3d9f8a
resource: hermes://session/20260727_155125_3d9f8a

# Conversation

- **Session ID:** `20260727_155125_3d9f8a`
- **Source:** tui
- **Model:** tencent/hy3:free
- **Started:** 2026-07-27T20:52:13Z
- **Ended:** 2026-07-30T10:36:33Z
- **Messages:** 541
- **Tokens:** 746890 in / 130987 out

---

### 👤 User — 2026-07-27T20:52:13Z

i am launching hermes with `hermes -p default` but it keeps going to the ai profile.

### 🤖 Assistant — 2026-07-27T20:52:24Z

<details><summary>Reasoning</summary>

The user is launching Hermes with `hermes -p default` but it keeps going to the `ai` profile. Let me investigate this issue.

Let me first understand the setup. The user has multiple profiles. They're running `hermes -p default` but it goes to `ai`. Let me look at the hermes CLI and how profile selection works.

Let me investigate the hermes-agent codebase. The repo is at /Volumes/AI/hermes-agent. Let me look at how the `-p` flag is parsed and how the default profile is determined.

Let me start by exploring.

</details>

**Tool call: search_files**

```json
{
  "pattern": "-p",
  "path": "/Volumes/AI/hermes-agent",
  "file_glob": "*.py",
  "limit": 20
}
```

**Tool call: search_files**

```json
{
  "pattern": "default_profile|profile.*default|get_profile",
  "path": "/Volumes/AI/hermes-agent",
  "file_glob": "*.py",
  "limit": 30
}
```

### 🤖 Assistant — 2026-07-27T20:53:32Z

<details><summary>Reasoning</summary>

Let me look at the cli.py around the profile resolution. The issue is `hermes -p default` keeps going to `ai` profile. Let me find where the profile is resolved from the `-p` argument

</details>

**Tool call: search_files**

```json
{
  "pattern": "add_argument.*-p|\"-p\"|'-p'|profile",
  "path": "/Volumes/AI/hermes-agent/cli.py",
  "file_glob": "*.py",
  "limit": 40
}
```

**Tool call: search_files**

```json
{
  "pattern": "get_active_profile_name|set_active_profile|active_profile",
  "path": "/Volumes/AI/hermes-agent",
  "file_glob": "*.py",
  "limit": 40
}
```

### 🤖 Assistant — 2026-07-27T20:53:37Z

<details><summary>Reasoning</summary>

The key is `hermes_cli.profiles`. Let me look at that module to understand how `-p` is parsed and how the active profile is resolved

</details>

**Tool call: search_files**

```json
{
  "pattern": "def get_active_profile_name|def set_active_profile|def get_profile_dir|def resolve_profile|HERMES_PROFILE|def parse_profile",
  "path": "/Volumes/AI/hermes-agent",
  "file_glob": "profiles.py"
}
```

### 🤖 Assistant — 2026-07-27T20:53:41Z

**Tool call: read_file**

```json
{
  "path": "/Volumes/AI/hermes-agent/hermes_cli/profiles.py",
  "offset": 1807,
  "limit": 120
}
```

### 🤖 Assistant — 2026-07-27T20:53:47Z

<details><summary>Reasoning</summary>

Now I understand `get_active_profile_name()` — it infers from `HERMES_HOME`. But the user is passing `-p default`. The question is how `-p` is parsed and whether it actually overrides. Let me look at the CLI argument parsing for `-p` and where the profile arg is consumed. Let me search for where `args.profile` is used

</details>

**Tool call: search_files**

```json
{
  "file_glob": "cli.py",
  "path": "/Volumes/AI/hermes-agent",
  "pattern": "args\\.profile|profile.*=.*args|\"--profile\"|\"--p\"|dest=.profile|resolve_profile_env"
}
```

### 🤖 Assistant — 2026-07-27T20:53:55Z

<details><summary>Reasoning</summary>

Hmm, the `-p` flag isn't found in cli.py directly. Let me search more broadly for where the `-p` argument is defined. Maybe it's defined in a subparser or in a different way. Let me search for "profile" in the argument parser

</details>

**Tool call: search_files**

```json
{
  "file_glob": "*.py",
  "path": "/Volumes/AI/hermes-agent",
  "pattern": "add_argument\\(.{0,40}-p|\"-p\",|'-p',|\"--profile\"|'--profile'"
}
```

**Tool call: search_files**

```json
{
  "file_glob": "*.py",
  "path": "/Volumes/AI/hermes-agent",
  "pattern": "resolve_profile_env|HERMES_PROFILE|set_active_profile|apply_profile"
}
```

### 🤖 Assistant — 2026-07-27T20:54:01Z

**Tool call: read_file**

```json
{
  "limit
