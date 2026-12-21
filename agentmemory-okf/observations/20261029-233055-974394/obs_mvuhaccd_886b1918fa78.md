---
type: file_edit
title: Add moveSessionToProfile to desktop projects store
description: Profile-side twin of moveSessionToProject
resource: agentmemory://observation/obs_mvuhaccd_886b1918fa78
tags: ["desktop store actions", "session move between profiles", "gateway RPC", "optimistic cache update", "session compression lineage", "error translation", "moveSessionToProject", "file_edit"]
timestamp: 2026-10-30T04:34:43.833530+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 6
confidence: 1
---
# Summary

Added a moveSessionToProfile function and ProfileMovePayload interface to the desktop projects store, mirroring the existing moveSessionToProject behavior. The function invokes the session.profile.move gateway RPC, translates session_busy errors, optimistically removes the session from the local sessions cache, and refreshes the project tree. This supports moving sessions between profiles while preserving recoverability via archive.

## Facts
- Added ProfileMovePayload interface with fields donor_retired: boolean, profile: string, session_key: string
- Added async function moveSessionToProfile(sessionId, toProfile, fromProfile?) returning Promise<ProfileMovePayload>
- Calls gateway RPC 'session.profile.move' with session_key, to_profile, and optional profile
- Maps error reason 'session_busy' to translated error sidebar.projects.moveBusy
- Removes moved session from $sessions cache using sessionMatchesStoredId filter, then calls refreshProjectTree()
- Backend carries full compression lineage and archives source rows rather than deleting them
- Edited file: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts
- Lint skipped: per-file tsc skipped due to project tsconfig aliases; use LSP or tsc -p tsconfig.json

## Concepts
- desktop store actions
- session move between profiles
- gateway RPC
- optimistic cache update
- session compression lineage
- error translation
- moveSessionToProject

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 6 · Confidence: 1_
