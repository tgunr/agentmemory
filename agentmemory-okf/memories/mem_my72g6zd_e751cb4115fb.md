---
type: Fact
title: # Define canonical folder layout and dedupe rules #2

source: hermes
session_id:
description: # Define canonical folder layout and dedupe rules #2

source: hermes
session_id: local-3508a3ab0ec05e5b5fbae9da5fc3b8997ad213b0603101357b33301d9e0c8bd8
resource: hermes://session/local-3508a3ab0ec05e5
resource: agentmemory://memory/mem_my72g6zd_e751cb4115fb
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/projects/Develop"]
timestamp: 2026-12-28T09:22:11.303Z
source: agentmemory
strength: 7
---
# Content

# Define canonical folder layout and dedupe rules #2

source: hermes
session_id: local-3508a3ab0ec05e5b5fbae9da5fc3b8997ad213b0603101357b33301d9e0c8bd8
resource: hermes://session/local-3508a3ab0ec05e5b5fbae9da5fc3b8997ad213b0603101357b33301d9e0c8bd8

# Conversation

- **Session ID:** `local-3508a3ab0ec05e5b5fbae9da5fc3b8997ad213b0603101357b33301d9e0c8bd8`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.5
- **Started:** 2026-12-27T21:30:20Z
- **Ended:** 2026-12-27T22:17:46Z
- **Messages:** 358
- **CWD:** `/Users/davec/projects/Develop`
- **Tokens:** 274936 in / 86325 out
- **Est. cost:** $0.0957

---

### 👤 User — 2026-12-27T21:31:53Z

# Kanban task t_70e97e4f: Define canonical folder layout and dedupe rules

Assignee: default
Status:   running
Workspace: dir @ /Users/davec/projects/Develop

## Body
GOAL: Decide the single target library structure and the rules that decide which copy of a duplicate survives, so consolidation has one unambiguous destination and no duplicate files, folders, artists or songs.

DEPENDS ON: the inventory and Apple Music state reports.

INPUTS:
- ~/music-consolidation/01-inventory.md and the manifests
- ~/music-consolidation/02-apple-state.md
- Reference note id local-31a11cfb58104a2bb6789bdd839e83e65c4cec9296d74923d07ff357e9357192
- Plex Music tree: /Volumes/alpha/media/music (READ-ONLY)
- Apple Music tree: /Volumes/alpha/media/itunes/Music/Media.localized/Music (READ-ONLY)

APPROACH:
1. Compare the two trees' naming conventions and Plex's expectations. Recommend which root becomes the single library (the user leans toward pointing Plex at the Apple Music folder) and justify it, including any downside (e.g. Media.localized path quirks, metadata files like .DS_Store, artwork, smart playlist deps).
2. Specify the exact layout convention (e.g. Artist/Album/NN - Track.ext) and how compilation/various-artists, multi-disc, and non-ASCII artist names are handled.
3. Define the identity rule for 'same song': audio content (duration + acoustic/audio hash such as chromaprint or ffmpeg md5 of the decoded stream) rather than filename. Give the concrete command-line recipe to compute it at scale.
4. Define precedence rules for which copy wins when two files are the same song but different quality (bitrate, codec, sample rate, DRM) and for which metadata source wins.
5. Define what happens to non-audio sidecars (cover.jpg, .cue, .m3u, .xml) and to files that are unique to one tree.
6. Call out the risk cases: same song different master, live vs studio same title, remixes, and near-duplicates that must NOT be merged.

OUTPUT: ~/music-consolidation/03-layout-and-dedupe.md with the chosen root, the layout spec, the identity + precedence rules, and a short list of decisions the user must confirm.

ACCEPTANCE: Rules are specific enough that a script could apply them without further judgment calls; every ambiguity is either resolved or listed as open with a recommendation.

## Prior attempts on this task
### Attempt 1 — timed_out (default, 2026-12-27 14:26, 1h ago)
_error_: Iteration budget exhausted (100/100) — task could not complete within the allowed iterations
_metadata_: `{"failures": 1, "retry_status": "ready"}`

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_0994e415 (completed 1h ago)
Analyzed Apple Music state per track: live Library.musicdb on mini.local has 132 tracks (1.310 GB, all LocalOnly, 130 DownloadedLocal, 111 files at recorded paths on the alpha share, 19 at mini-local paths, 2 elsewhere on mini), while the 2026-07-13 backup holds 41,939 tracks / 246.159 GB (Matched 26,105 / 145.058 GB, Uploaded 9,898 / 54.901 GB, AppleMusic 5,392 / 42.697 GB, Purchased 468 / 2.858 GB, NoLongerAvailable 76 / 0.645 GB). Wrote ~/music-consolidation/02-apple-state.md plus per-track TSVs for the live 132 tracks and the backup 41,939 tracks and the 73-row apple↔Plex match table. Hypothesis verdict: CONFIRMED for Matched and CONFIRMED for Purchased (32 live is_itunes_matched and 35 live Purchased AAC entries are Download
