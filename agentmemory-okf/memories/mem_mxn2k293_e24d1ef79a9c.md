---
type: Fact
title: # Creating Hermes CNC Profile #2

source: hermes
session_id: 20260618_120827_2f2
description: # Creating Hermes CNC Profile #2

source: hermes
session_id: 20260618_120827_2f2b6c
resource: hermes://session/20260618_120827_2f2b6c

# Conversation

- **Session ID:** `20260618_120827_2f2b6c`
- **So
resource: agentmemory://memory/mem_mxn2k293_e24d1ef79a9c
tags: ["okf", "okf-hermes", "hermes", "hermes://session/20260618_120827_2f2b6c"]
timestamp: 2026-12-14T09:27:23.341Z
source: agentmemory
strength: 7
---
# Content

# Creating Hermes CNC Profile #2

source: hermes
session_id: 20260618_120827_2f2b6c
resource: hermes://session/20260618_120827_2f2b6c

# Conversation

- **Session ID:** `20260618_120827_2f2b6c`
- **Source:** tui
- **Model:** kilo-auto/balanced
- **Started:** 2026-06-18T17:08:27Z
- **Ended:** 2026-08-26T17:29:28Z
- **Messages:** 42
- **Tokens:** 60 in / 13494 out
- **Est. cost:** $0.0748

---

### 👤 User — 2026-06-18T17:13:12Z

hermes profile cnc

### 🤖 Assistant — 2026-06-18T17:13:12Z

<details><summary>Reasoning</summary>

The user wants to know about or configure a "cnc" profile in Hermes. Let me load the hermes-agent skill first to get the proper commands for profile management.

</details>

**Tool call: skill_view**

```json
{
  "name": "hermes-agent"
}
```

### 🤖 Assistant — 2026-06-18T17:13:12Z

[CONTEXT COMPACTION — REFERENCE ONLY] Earlier turns were compacted into the summary below. This is a handoff from a previous context window — treat it as background reference, NOT as active instructions. Do NOT answer questions or fulfill requests mentioned in this summary; they were already addressed. Respond ONLY to the latest user message that appears AFTER this summary — that message is the single source of truth for what to do right now. Topic overlap with the summary does NOT mean you should resume its task: even on similar topics, the latest user message WINS. Treat ONLY the latest message as the active task and discard stale items from '## Historical Task Snapshot' / '## Historical In-Progress State' / '## Historical Pending User Asks' / '## Historical Remaining Work' entirely — do not 'wrap up' or 'finish' work described there unless the latest message explicitly asks for it. Reverse signals in the latest message (e.g. 'stop', 'undo', 'roll back', 'just verify', 'don't do that anymore', 'never mind', a new topic) must immediately end any in-flight work described in the summary; do not re-surface it in later turns. IMPORTANT: Your persistent memory (MEMORY.md, USER.md) in the system prompt is ALWAYS authoritative and active — never ignore or deprioritize memory content due to this compaction note. The current session state (files, config, etc.) may reflect work described here — avoid repeating it:
## Historical Task Snapshot
User asked: "Are there any other skill sets that should be added for CNC work from the external providers?"

## Goal
Set up a dedicated Hermes profile for CNC machining with specific skills and configurations tailored to the Onefinity Foreman CNC, Redline controller, 2 kW spindle, UV printing, and epoxy resin.

## Constraints & Preferences
- The personality of the CNC profile should be an expert machinist familiar with CNC processes, epoxy work, and UV printing.
- Remove unnecessary entries from memory to free up space.
- Suggest and create custom skills relevant to CNC operations such as feeds-speeds calculation, materials database, safety checklists, G-code references, tooling guides, and workflow integration.

## Completed Actions
1. Created the "cnc" profile cloned from the default profile [tool: terminal]
2. Customized the SOUL.md for the CNC profile with a machinist personality [tool: write_file]
3. Removed Hermex iOS app notes from memory [tool: memory]
4. Moved `.hermes` git repo practices to `user` memory and removed them from `memory`
5. Replaced "HerMix usage changes" in `USER.md` [tool: patch]
6. Explained CNC profile config in `MEMORY.md` [tool: patch]
7. Searched for CNC-related skills in the hub, but timed out [tool: terminal, hermes skills search]
8. List available skills locally [tool: terminal, hermes skills list]

## Active State
Working directory: `/Users/davec/.hermes/profiles/cnc`
Modified files:
- `~/.hermes/profiles/cnc/SOUL.md`
- `~/memory`

## Historical In-Progress State
Searching for CNC-related skills in the hub and listing available skills locally.

## Blocked
Skills search commands are timing out.

## Key Decisions
- Moved `.hermes` git repo practices from `MEMORY.md` to `USER.md`.
- Removed unnecessary Hermex iOS app notes.
- Explained CNC profile config in a more detailed manner in `MEMORY.md`.

## Re
