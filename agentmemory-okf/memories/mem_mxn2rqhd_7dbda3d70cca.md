---
type: Fact
title: # Terminal profile and folder mismatch

source: hermes
session_id: 20260727_1538
description: # Terminal profile and folder mismatch

source: hermes
session_id: 20260727_153825_37e8a9
resource: hermes://session/20260727_153825_37e8a9

# Conversation

- **Session ID:** `20260727_153825_37e8a9`

resource: agentmemory://memory/mem_mxn2rqhd_7dbda3d70cca
tags: ["okf", "okf-hermes", "hermes", "hermes://session/20260727_153825_37e8a9"]
timestamp: 2026-12-14T09:33:20.573Z
source: agentmemory
strength: 7
---
# Content

# Terminal profile and folder mismatch

source: hermes
session_id: 20260727_153825_37e8a9
resource: hermes://session/20260727_153825_37e8a9

# Conversation

- **Session ID:** `20260727_153825_37e8a9`
- **Source:** tui
- **Model:** tencent/hy3:free
- **Started:** 2026-07-27T20:39:36Z
- **Ended:** 2026-07-27T20:45:37Z
- **Messages:** 28
- **Tokens:** 68078 in / 12014 out

---

### 👤 User — 2026-07-27T20:39:36Z

Why is my current folder in /Volumes/AI/agentmemory when I have the terminal set for the default profile, which should be /user/DaveC? 

### 🤖 Assistant — 2026-07-27T20:39:51Z

<details><summary>Reasoning</summary>

The user is asking about why their current folder is `/Volumes/AI/agentmemory` when they have the terminal set for the default profile, which should be `/user/DaveC`.

Let me think about this. The user mentions "terminal set for the default profile" and expects `/user/DaveC`. But the system prompt says the current working directory is `/Users/davec` and the active Hermes profile is `ai`, not `default`.

Wait, let me re-read. The user says "I have the terminal set for the default profile". But the system context says "Active Hermes profile: ai". And the working directory in the system prompt is `/Users/davec`.

Hmm, but the user is asking about `/Volumes/AI/agentmemory` and expecting `/user/DaveC`. This seems like there might be some confusion. Let me investigate the actual state.

Actually, I should investigate this rather than guess. Let me check:
1. What's the actual current working directory?
2. What profile is active?
3. What's the terminal configuration?

The user's question has some inconsistencies with what I see in the system prompt. Let me actually look at the real state of things. Let me check the terminal's actual cwd, the Hermes config, and profile settings.

Let me run some commands to investigate. I should not just guess — I should verify the actual state.

Let me check:
- `pwd` in terminal
- The Hermes config for profiles
- Where the terminal "set for default profile" config lives

Actually, the key thing: the system prompt says working directory is `/Users/davec` and active profile is `ai`. But the user says they're in `/Volumes/AI/agentmemory` and expect `/user/DaveC`. There's a discrepancy. Let me investigate the real filesystem state and config.

Let me look at the Hermes profile config to understand how the terminal cwd is determined per

</details>

**Tool call: terminal**

```json
{
  "command": "echo \"=== pwd ===\"; pwd; echo \"=== HOME ===\"; echo $HOME; echo \"=== whoami ===\"; whoami; echo \"=== Hermes profile env ===\"; env | grep -i hermes; echo \"=== ls /Volumes/AI ===\"; ls -la /Volumes/AI 2>/dev/null | head -40"
}
```

**Tool call: search_files**

```json
{
  "pattern": "agentmemory",
  "target": "files",
  "path": "/Users/davec/.hermes"
}
```

### 🤖 Assistant — 2026-07-27T20:41:03Z

<details><summary>Reasoning</summary>

Interesting. The actual state:
- `pwd` = `/Users/davec` (not `/Volumes/AI/agentmemory`)
- `HOME` = `/Users/davec`
- `HERMES_HOME=/Users/davec/.hermes/profiles/ai` — this is the **ai** profile, NOT the default profile
- `HERMES_CWD=/Users/davec`

So the premise of the question is partly wrong. The actual cwd is `/Users/davec`, not `/Volumes/AI/agentmemory`. And the active profile is `ai`, not `default`.

Wait, the user says "I have the terminal set for the default profile, which should be /user/DaveC". Note they wrote `/user/DaveC` (lowercase user, capital DaveC) — probably a typo for `/Users/davec`. And they think the terminal is set for the default profile.

But the evidence shows:
1. The current working directory is `/Users/davec`, not `/Volumes/AI/agentmemory`.
2. The active Hermes profile is `ai` (HERMES_HOME=/Users/davec/.hermes/profiles/ai), not `default`.

So there are two misconceptions in the question:
- The cwd is actually `/Users/davec`, not `/Volumes/AI/agentmemory`.
- The profile is `ai`, not `default`.

But wait — maybe the user's perception comes from somewhere else. Maybe they're looking at a different terminal, or the `default` profile's config has a cwd set. Let me check the profil
