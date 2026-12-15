---
type: Fact
title: # Setting Hermes Profile Root Folder

source: hermes
session_id: 20260727_115553
description: # Setting Hermes Profile Root Folder

source: hermes
session_id: 20260727_115553_960968
resource: hermes://session/20260727_115553_960968

# Conversation

- **Session ID:** `20260727_115553_960968`
- 
resource: agentmemory://memory/mem_mxn2dn6p_6432168be13a
tags: ["okf", "okf-hermes", "hermes", "/Users/davec"]
timestamp: 2026-12-14T09:33:06.290Z
source: agentmemory
strength: 7
---
# Content

# Setting Hermes Profile Root Folder

source: hermes
session_id: 20260727_115553_960968
resource: hermes://session/20260727_115553_960968

# Conversation

- **Session ID:** `20260727_115553_960968`
- **Source:** cli
- **Model:** kilo-auto/free
- **Started:** 2026-07-27T16:58:24Z
- **Messages:** 597
- **CWD:** `/Users/davec`
- **Tokens:** 1301376 in / 26117 out

---

### 👤 User — 2026-07-27T16:58:24Z

how do i set the root folder for a profile, this current profile should be rooted at /Volumes/AI

### 🤖 Assistant — 2026-07-27T16:58:28Z

<details><summary>Reasoning</summary>

The user is asking about how to set the root folder for a Hermes profile. Let me look at the available skills and documentation to understand how profiles work in Hermes.

</details>

**Tool call: skill_view**

```json
{
  "name": "profile-management"
}
```

**Tool call: skill_view**

```json
{
  "name": "hermes-agent"
}
```

### 🤖 Assistant — 2026-07-27T16:58:36Z

<details><summary>Reasoning</summary>

The user wants to set the root folder for their `ai` profile to `/Volumes/AI`. Let me look at the profile management skill and the Hermes agent skill for relevant info.

From the profile-management skill, I can see that profiles are stored at `~/.hermes/profiles/<name>/` and the active profile's home is determined by `HERMES_HOME` env var or the profile system.

The key question is: how does one set a profile's "root folder"? Looking at the Hermes agent docs, profiles use `~/.hermes/profiles/<name>/` with the same layout as the default profile. The `HERMES_HOME` env var points to the active profile's home.

But the user wants their `ai` profile to be rooted at `/Volumes/AI`. Let me check if there's a config option for this - like a `home` or `root` or `cwd` setting in the profile config.

Let me look at the hermes-agent skill more carefully. The config path is `~/.hermes/config.yaml` for the default profile, and `~/.hermes/profiles/<name>/config.yaml` for named profiles.

I should look at what config options are available. The `terminal.cwd` is mentioned in the config sections table. But that's per-session, not a profile root.

Let me check if there's a `profile.root` or similar setting, or if the profile's home directory IS its root. Looking at the skill:

- "A profile is a persistent, isolated Hermes home directory (config, sessions, skills, plugins, memories)"
- "Profile operations are HOME-anchored, not HERMES_HOME-anchored"
- The profile path is `~/.hermes/profiles/<name>/`

So it seems like the profile system doesn't have a "root folder" concept per se — the profile IS the home directory. But the user might be asking about the working directory or the `home` directory that Hermes uses for a profile.

Let me look more carefully. The user says "this current profile should be rooted at /Volumes/AI". Maybe they want to change where the profile stores its data, or set a workspace root.

Actually, let me re-read the memory. The user has `ai` profile at `/Volumes/AI/hermes-agent`. The `ai` profile is for hermes-agent development. They probably want to set the profile's home directory to `/Volumes/AI` instead of the default `~/.hermes/profiles/ai/`.

Wait, let me look at the profile management skill again more carefully. It says:
- "Profile operations are HOME-anchored, not HERMES_HOME-anchored — _get_profiles_root() returns Path.home() / '.hermes' / 'profiles', NOT get_hermes_home() / 'profiles'"

So profiles are always under `~/.hermes/profiles/<name>/`. There's no setting to change that.

But the user might want something different — maybe they want to set the `cwd` or working directory for the profile, or maybe they want to set a `home` or `root` config option.

Let me check the hermes config options more carefully. The config has sections like `terminal` with `cwd`. But that's the terminal working directory for tool execution.

Actually, re-reading the user's question more carefully: "how do i set the root folder for a profile, this current profile should be rooted at /Volumes/AI". 

Given the context from memory:
- The `ai` profile is for hermes-agent development at `/Volumes/AI/hermes-agen
