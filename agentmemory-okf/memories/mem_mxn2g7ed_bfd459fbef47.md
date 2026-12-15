---
type: Fact
title: # Set profile default

source: hermes
session_id: 20260829_044820_c3529e
resourc
description: # Set profile default

source: hermes
session_id: 20260829_044820_c3529e
resource: hermes://session/20260829_044820_c3529e

# Conversation

- **Session ID:** `20260829_044820_c3529e`
- **Source:** tui
resource: agentmemory://memory/mem_mxn2g7ed_bfd459fbef47
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/CarltonCrafted"]
timestamp: 2026-12-14T09:36:59.821Z
source: agentmemory
strength: 7
---
# Content

# Set profile default

source: hermes
session_id: 20260829_044820_c3529e
resource: hermes://session/20260829_044820_c3529e

# Conversation

- **Session ID:** `20260829_044820_c3529e`
- **Source:** tui
- **Model:** tencent/hy3:free
- **Started:** 2026-08-29T09:48:51Z
- **Ended:** 2026-08-29T09:55:06Z
- **Messages:** 55
- **CWD:** `/Volumes/projects/CarltonCrafted`
- **Tokens:** 76911 in / 17077 out

---

### 👤 User — 2026-08-29T09:48:51Z

profile default

### 🤖 Assistant — 2026-08-29T09:48:57Z

<details><summary>Reasoning</summary>

The user input is just "profile default" - this seems incomplete or ambiguous. Let me think about what they might mean.

Looking at the context, I'm running under the "cc" Hermes profile. The user says "profile default". This could be a request to switch to the default profile, or it could be referring to something about profiles.

Actually, this is quite ambiguous. Let me consider - the system message says "Active Hermes profile: cc. This session reads and writes /Users/davec/.hermes/profiles/cc/." And "The default profile's data lives at /Users/davec/.hermes/skills/..."

The user typing "profile default" might be a command to switch to the default profile, or check the default profile. This is ambiguous enough that I should clarify what they want.

But wait - this is a very short message. It could be:
1. A request to switch to the default profile
2. A request to see what the default profile is
3. A typo/incomplete message

Given the ambiguity, and that switching profiles is a significant action that would change my context (skills, memories, etc.), I should clarify. Actually, let me reconsider - maybe they want me to use the default profile's settings or look at it.

Let me ask a clarifying question since this is ambiguous and could lead to a significant context change.

Actually, I should think about whether there's a clear interpretation. "profile default" - in Hermes, there might be a concept of the default profile vs the cc profile. The user is currently on cc. They might want to know about or switch to default.

This is genuinely ambiguous. Let me clarify with the user rather than guessing and potentially doing something disruptive (like the agent context migration skill or switching profiles).

I'll ask what they mean by "profile default."

</details>

**Tool call: clarify**

```json
{
  "questions": [
    {
      "question": "What do you mean by \"profile default\"? You're currently on the `cc` Hermes profile.",
      "choices": [
        "Show me what the default profile is / its path and contents",
        "Switch this session to the default profile",
        "Tell me the difference between `cc` and default profiles",
        "Something else (I'll specify)"
      ]
    }
  ]
}
```

### 🤖 Assistant — 2026-08-29T09:49:19Z

<details><summary>Reasoning</summary>

The user wants to switch this session to the default profile. Let me think about how to do this.

The environment says:
- Active Hermes profile: cc. This session reads and writes /Users/davec/.hermes/profiles/cc/. The default profile's data lives at /Users/davec/.hermes/skills/, /Users/davec/.hermes/plugins/, /Users/davec/.hermes/cron/, /Users/davec/.hermes/memories/ — those belong to a different session run from a different shell. Do NOT modify another profile's skills/plugins/cron/memories unless the user explicitly directs you to.

So the "default" profile is the root ~/.hermes/ directory. The cc profile is at ~/.hermes/profiles/cc/.

To switch profiles, I should use the `hermes` CLI. Let me check how to do this. I should load the hermes-agent skill first since this is about configuring Hermes itself.

Actually, the question is about switching the active profile. Let me think about the mechanism. In Hermes, profiles are configured. The session is currently running under the `cc` profile. How do I switch the session profile?

There might be a `hermes profile` command or environment variable. Let me check the hermes-agent skill and look at how profiles work.

Let me check the hermes CLI help for profile management.

Actually, switching the profile for th
