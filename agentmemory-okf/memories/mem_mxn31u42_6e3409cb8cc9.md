---
type: Fact
title: # Listing Recent Chat Sessions

source: hermes
session_id: bdfb2d7c-28e8-404c-a6
description: # Listing Recent Chat Sessions

source: hermes
session_id: bdfb2d7c-28e8-404c-a670-921b0f807430
resource: hermes://session/bdfb2d7c-28e8-404c-a670-921b0f807430

# Conversation

- **Session ID:** `bdfb
resource: agentmemory://memory/mem_mxn31u42_6e3409cb8cc9
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes"]
timestamp: 2026-12-14T09:41:12.317Z
source: agentmemory
strength: 7
---
# Content

# Listing Recent Chat Sessions

source: hermes
session_id: bdfb2d7c-28e8-404c-a670-921b0f807430
resource: hermes://session/bdfb2d7c-28e8-404c-a670-921b0f807430

# Conversation

- **Session ID:** `bdfb2d7c-28e8-404c-a670-921b0f807430`
- **Source:** acp
- **Model:** kilo-auto/balanced
- **Started:** 2026-06-18T17:31:50Z
- **Ended:** 2026-07-08T11:06:21Z
- **Messages:** 45
- **CWD:** `/Users/davec/.hermes`
- **Tokens:** 174 in / 8308 out
- **Est. cost:** $0.1544

---

### 👤 User — 2026-06-18T17:38:04Z

/sessions

### 🤖 Assistant — 2026-06-18T17:38:04Z

<details><summary>Reasoning</summary>

The user typed "/sessions" which means they want to see recent sessions. I'll use session_search() with no args to browse recent sessions.

</details>

**Tool call: session_search**

```json
{}
```

### 🤖 Assistant — 2026-06-18T17:38:04Z

<details><summary>Reasoning</summary>

The session_search returned 3 recent sessions. I'll present them clearly to the user.

</details>

Here are your most recent sessions:

| # | Title | Source | Messages | Last Active |
|---|-------|--------|----------|-------------|
| 1 | **Viewing Recent Chat Sessions** | acp | 89 | just now |
| 2 | **Creating Hermes CNC Profile #2** | tui | 42 | ~50 min ago |
| 3 | **Pruning skill sets #2** | tui | 137 | ~2 hr ago |

Pick one to scroll through, or give me a search term to find something specific!

### 👤 User — 2026-06-18T17:38:04Z

[Active file: .hermes/profiles/cnc/projects.yaml]
[Open tabs: .hermes/.gitignore, .hermes/profiles/cnc/projects.yaml]

#2

### 🤖 Assistant — 2026-06-18T17:38:04Z

<details><summary>Reasoning</summary>

The user just said "/2" which in session viewer context means "go to session #2" — i.e., session ID `20260618_120827_2f2b6c` ("Creating Hermes CNC Profile #2").

</details>

**Tool call: session_search**

```json
{
  "session_id": "20260618_120827_2f2b6c"
}
```

### 🤖 Assistant — 2026-06-18T17:38:04Z

<details><summary>Reasoning</summary>

The session got cut off in the read mode. Let me also look at the beginning to give the user a better overview. Let me scroll around the beginning of the session to show the goal.

</details>

**Tool call: session_search**

```json
{
  "session_id": "20260618_120827_2f2b6c",
  "around_message_id": 7450,
  "window": 5
}
```

### 🤖 Assistant — 2026-06-18T17:38:04Z

<details><summary>Reasoning</summary>

Let me scroll the tail of the session to see what the final state was.

</details>

**Tool call: session_search**

```json
{
  "around_message_id": 7490,
  "session_id": "20260618_120827_2f2b6c",
  "window": 5
}
```

### 🤖 Assistant — 2026-06-18T17:38:04Z

<details><summary>Reasoning</summary>

The user wants to see session #2. Let me scroll to the end to see how it resolved, and also get the early part to give a summary.


</details>

**Tool call: session_search**

```json
{
  "around_message_id": 7510,
  "session_id": "20260618_120827_2f2b6c",
  "window": 5
}
```

### 🤖 Assistant — 2026-06-18T17:38:04Z

<details><summary>Reasoning</summary>

Let me get the rest of the session to see how it ended.

</details>

**Tool call: session_search**

```json
{
  "around_message_id": 7525,
  "session_id": "20260618_120827_2f2b6c",
  "window": 5
}
```

### 🤖 Assistant — 2026-06-18T17:38:04Z

<details><summary>Reasoning</summary>

The session ended somewhere between 7510 and 7525. Let me try scrolling forward from 7510.


</details>

**Tool call: session_search**

```json
{
  "around_message_id": 7520,
  "session_id": "20260618_120827_2f2b6c",
  "window": 5
}
```

### 🤖 Assistant — 2026-06-18T17:38:04Z

<details><summary>Reasoning</summary>

Now I have the full picture of sessions/#2. Let me summarize.

</details>

**Session #2 — Creating Hermes CNC Profile #2**
`tui • 42 messages • June 18, 2026 at 12:08 PM`

Summary:

You asked to set up a dedicated CNC profile. The session created the profile at `~/.hermes/profiles/cnc/`, configured `SOUL.md` with a machinist-mentor personality (Onefinity Foreman, Redline controller, 2 kW spindle), and then wrote **7 CNC-specific skills** under `skills/cnc/`:

| Skill | Focus |
|---|---|
| `feeds-speeds-calculator` | SFM/chip load formulas, tabl
