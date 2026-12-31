---
type: Fact
title: # Write end-to-end consolidation and Plex cutover plan #4

source: hermes
sessio
description: # Write end-to-end consolidation and Plex cutover plan #4

source: hermes
session_id: local-c1bd23a833f6ec5cd9b431b048beeb89f987b80537a6ab47085a1c16624bc460
resource: hermes://session/local-c1bd23a833
resource: agentmemory://memory/mem_my8hyula_da343409f3a4
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/projects/Develop"]
timestamp: 2026-12-29T09:21:54.811Z
source: agentmemory
strength: 7
---
# Content

# Write end-to-end consolidation and Plex cutover plan #4

source: hermes
session_id: local-c1bd23a833f6ec5cd9b431b048beeb89f987b80537a6ab47085a1c16624bc460
resource: hermes://session/local-c1bd23a833f6ec5cd9b431b048beeb89f987b80537a6ab47085a1c16624bc460

# Conversation

- **Session ID:** `local-c1bd23a833f6ec5cd9b431b048beeb89f987b80537a6ab47085a1c16624bc460`
- **Source:** kanban
- **Model:** kilo-auto/efficient
- **Started:** 2026-12-28T13:32:10Z
- **Ended:** 2026-12-28T13:59:28Z
- **Messages:** 127
- **CWD:** `/Users/davec/projects/Develop`
- **Tokens:** 140905 in / 69925 out

---

### 👤 User — 2026-12-28T13:32:43Z

# Kanban task t_d4f31c79: Write end-to-end consolidation and Plex cutover plan

Assignee: default
Status:   running
Workspace: dir @ /Users/davec/projects/Develop

## Body
GOAL: Produce the final, ordered, reversible execution plan for consolidating Apple Music and Plex Music into one folder with zero duplicates, ending with Plex pointed at that folder.

DEPENDS ON: inventory, Apple Music state analysis, and the layout/dedupe rules.

INPUTS:
- ~/music-consolidation/01-inventory.md, 02-apple-state.md, 03-layout-and-dedupe.md
- Reference note id local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192

APPROACH: Write the plan as numbered phases, each with exact commands (macOS/zsh), expected duration/space, verification step, and rollback:
1. Preflight: free-space check on /Volumes/alpha, full backup recommendation, quit Music/Plex Media Server, snapshot of the library DB.
2. Download phase: get every cloud-only Apple Music item onto disk (Music.app 'Download' for the library, plus handling of purchased-but-not-downloaded items), in batches, with a way to verify each batch landed.
3. Relocation phase: for every file already on disk (Apple Music or Plex) that Apple Music does not know about, get it into the Apple Music library so its Finder location becomes correct. State clearly whether this is Copy-to-library (user's observation) or a direct path fix, and whether Purchased entries behave the same.
4. Turn matching off (Music.app setting) and explain the exact consequences/order: matching off only AFTER everything is downloaded and located, per the user's goal.
5. Dedupe/merge phase: apply the identity + precedence rules, move losers into a quarantine folder (never delete outright), and log every action in a reversible manifest.
6. Cutover: point Plex at the consolidated folder, rescan, and fix the metadata agent if library layout changed.
7. Verification: assert one folder, zero duplicate audio hashes, zero dangling paths, Plex track count matches expectations, and Music.app plays a sample of formerly-matched and formerly-purchased tracks.

Include a 'suggestions and changes' section: anything the user should reconsider (e.g. keeping Plex naming, not merging certain near-duplicates, whether Plex should instead point at a symlink, keeping the old tree read-only for N days).

OUTPUT: ~/music-consolidation/PLAN.md (the deliverable) and a short summary in your final message with the top 3 risks.

ACCEPTANCE: The plan is executable top-to-bottom by someone with no extra context, every destructive step is preceded by a verification and has a rollback, and the final state it produces is exactly one folder with all music for both iTunes and Plex and no duplicates.

## Prior attempts on this task
### Attempt 1 — timed_out (default, 2026-12-27 16:42, 14h ago)
_error_: Iteration budget exhausted (100/100) — task could not complete within the allowed iterations
_metadata_: `{"failures": 1, "retry_status": "ready"}`

### Attempt 2 — gave_up (default, 2026-12-27 17:08, 14h ago)
_error_: Iteration budget exhausted (100/100) — task could not complete within the allowed iterations
_metadata_: `{"effective_limit": 2, "failures": 2, "limit_source": "dispatcher", "retry_status": "ready", "trigger_outcome": "timed_out"}`

### Attempt 3 — gave_up (default, 2026-12-27 17:39, 13h ago)
_error_: Iteration budget exhausted (100/100) — task could not complete within the allowed iterations
_metadata_: `{"effective_limit": 2, "failures": 3, "limit_source": "dispatcher", "retry_status": "ready", "trigger_outcome": "timed_out"}`

## Parent task results
_Handoffs from upstream task
