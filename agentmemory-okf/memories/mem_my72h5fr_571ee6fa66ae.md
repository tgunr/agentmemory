---
type: Fact
title: # Write end-to-end consolidation and Plex cutover plan #2

source: hermes
sessio
description: # Write end-to-end consolidation and Plex cutover plan #2

source: hermes
session_id: local-4ff25f54e0c9eec2f6ede418653a4bc31a82430caa73f34eec19f190f94e3c7c
resource: hermes://session/local-4ff25f54e0
resource: agentmemory://memory/mem_my72h5fr_571ee6fa66ae
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/projects/Develop"]
timestamp: 2026-12-28T09:23:26.696Z
source: agentmemory
strength: 7
---
# Content

# Write end-to-end consolidation and Plex cutover plan #2

source: hermes
session_id: local-4ff25f54e0c9eec2f6ede418653a4bc31a82430caa73f34eec19f190f94e3c7c
resource: hermes://session/local-4ff25f54e0c9eec2f6ede418653a4bc31a82430caa73f34eec19f190f94e3c7c

# Conversation

- **Session ID:** `local-4ff25f54e0c9eec2f6ede418653a4bc31a82430caa73f34eec19f190f94e3c7c`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.5
- **Started:** 2026-12-27T23:08:22Z
- **Ended:** 2026-12-27T23:43:49Z
- **Messages:** 322
- **CWD:** `/Users/davec/projects/Develop`
- **Tokens:** 210380 in / 122590 out
- **Est. cost:** $0.0949

---

### 👤 User — 2026-12-27T23:08:54Z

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
### Attempt 1 — timed_out (default, 2026-12-27 16:42, 25m ago)
_error_: Iteration budget exhausted (100/100) — task could not complete within the allowed iterations
_metadata_: `{"failures": 1, "retry_status": "ready"}`

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_0994e415 (completed 2h ago)
Analyzed Apple Music state per track: live Library.musicdb on mini.local has 132 tracks (1.310 GB, all LocalOnly, 130 DownloadedLocal, 111 files at recorded paths on the alpha share, 19 at mini-local paths, 2 elsewhere on mini), while the 2026-07-13 backup holds 41,939 tracks / 246.159 GB (Matched 26,105 / 1
