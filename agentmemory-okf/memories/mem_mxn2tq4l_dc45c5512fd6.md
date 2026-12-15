---
type: Fact
title: # Fix hermes -p default showing cc profile

source: hermes
session_id: 20260804_
description: # Fix hermes -p default showing cc profile

source: hermes
session_id: 20260804_132551_abb885
resource: hermes://session/20260804_132551_abb885

# Conversation

- **Session ID:** `20260804_132551_abb8
resource: agentmemory://memory/mem_mxn2tq4l_dc45c5512fd6
tags: ["okf", "okf-hermes", "hermes", "/Users/davec"]
timestamp: 2026-12-14T09:34:53.664Z
source: agentmemory
strength: 7
---
# Content

# Fix hermes -p default showing cc profile

source: hermes
session_id: 20260804_132551_abb885
resource: hermes://session/20260804_132551_abb885

# Conversation

- **Session ID:** `20260804_132551_abb885`
- **Source:** tui
- **Model:** tencent/hy3:free
- **Started:** 2026-08-04T18:27:22Z
- **Ended:** 2026-08-06T16:34:46Z
- **Messages:** 80
- **CWD:** `/Users/davec`
- **Tokens:** 115306 in / 47373 out

---

### 👤 User — 2026-08-04T18:27:23Z

I started this session with `hermes  -p default` but it comes up in cc profile

### 🤖 Assistant — 2026-08-04T18:27:38Z

<details><summary>Reasoning</summary>

The user is saying they started the session with `hermes -p default` but it comes up in the cc profile. Let me investigate this issue. This is about Hermes Agent configuration — I should load the `hermes-agent` skill to understand the configuration.

Let me think about what's happening. The user ran `hermes -p default` but the session is running under the `cc` profile. There's a discrepancy. Let me look at the configuration and understand the profile system.

Actually, the system prompt says: "Active Hermes profile: cc. This session reads and writes /Users/davec/.hermes/profiles/cc/profiles/cc/. The default profile's data lives at /Users/davec/.hermes/profiles/cc/skills/..."

Wait, that's odd. The default profile's data lives at `/Users/davec/.hermes/profiles/cc/...`? That suggests there's something weird with the profile setup.

Let me investigate. First, let me load the hermes-agent skill since this is about Hermes configuration. Also let me check the actual profile directories and config.

Let me do this investigation. I'll batch independent calls:
1. Load hermes-agent skill
2. Look at the hermes config
3. Check the profile directories

Let me start

</details>

**Tool call: skill_view**

```json
{
  "name": "hermes-agent"
}
```

**Tool call: terminal**

```json
{
  "command": "echo \"=== hermes config location ===\"; ls -la ~/.hermes/ 2>/dev/null; echo \"=== config.yaml ===\"; cat ~/.hermes/config.yaml 2>/dev/null | head -50"
}
```

**Tool call: terminal**

```json
{
  "command": "echo \"=== profiles dir ===\"; ls -la ~/.hermes/profiles/ 2>/dev/null; echo \"=== nested cc ===\"; ls -la ~/.hermes/profiles/cc/ 2>/dev/null"
}
```

### 🤖 Assistant — 2026-08-04T18:27:57Z

<details><summary>Reasoning</summary>

Let me understand this. The user started a session with `hermes -p default` but it comes up in `cc` profile.

I see there's a `default` profile directory at `~/.hermes/profiles/default/` AND there's a `cc` profile. But the system prompt says "Active Hermes profile: cc".

Also notice there's an `active_profile` file in `~/.hermes/` that is 3 bytes. Let me check it. Also there's the issue — the system prompt says:

"Active Hermes profile: cc. This session reads and writes /Users/davec/.hermes/profiles/cc/profiles/cc/. The default profile's data lives at /Users/davec/.hermes/profiles/cc/skills/, /Users/davec/.hermes/profiles/cc/plugins/, /Users/davec/.hermes/profiles/cc/cron/, /Users/davec/.hermes/profiles/cc/memories/ — those belong to a different session run from a different shell."

Wait, this is interesting. The system prompt says the active profile is `cc` and the data path is `/Users/davec/.hermes/profiles/cc/profiles/cc/`. That path has `profiles/cc` nested inside. That's weird — it suggests a nested profile structure.

And there's also a nested `profiles` directory inside the `cc` profile:
```
drwx------@  3 davec  staff        96 Jul 29 07:10 profiles
```
Inside `~/.hermes/profiles/cc/profiles/` — that's a nested profiles directory.

So the issue: when running `hermes -p default`, the session is coming up in the `cc` profile instead of `default`.

Let me check the `active_profile` file and what `hermes profile` commands say. Let me also check the `default` profile directory contents.

Let me investigate:
1. `cat ~/.hermes/active_profile`
2. `hermes profile list`
3. `hermes profile show default`
4. `hermes profile show cc`
5. Check the `default` profile dir.

Let me also check how the profile is resolved. The system prompt path `/Users/davec/.hermes/profiles/cc/profile
