---
type: CommandRun
title: Searched for Move to profile symbols across branches
description: Compared upstream/main against commit 8a4c1b8d84
resource: agentmemory://observation/obs_mxiwno1m_b7668a40f6e8
tags: ["git symbol search", "Move to profile", "profile_move", "commit comparison", "commandrun"]
timestamp: 2026-12-11T11:31:10.330148+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 4
confidence: 1
---
# Summary

Investigated whether a "Move to profile" feature exists in upstream/main by grepping for related symbols. No matches were found in upstream/main, but commit 8a4c1b8d84 contains extensive implementations across frontend, backend (profile_move method), and tests, indicating the feature exists in that commit but is absent from the main branch.

## Facts
- Command searched for moveToProfile, moveSessionToProfile, "Move to profile", profile_move in upstream/main and commit 8a4c1b8d84 across apps/desktop/src, gateway, tui_gateway
- upstream/main returned no matches for any of the searched symbols
- Commit 8a4c1b8d84 adds a 'Move to profile' submenu to the session actions menu with frontend strings, a backend profile_move method, and authority/session tests
- Backend profile_move must carry the whole compression lineage and archive
- Task ID: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729

## Concepts
- git symbol search
- Move to profile
- profile_move
- commit comparison

## Files
- `apps/desktop/src`
- `gateway`
- `tui_gateway`

_Importance: 4 · Confidence: 1_
