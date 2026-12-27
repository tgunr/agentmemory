---
type: Search
title: Located profile and session management exports in Hermes store
description: Grep search in ~/.hermes/hermes-agent/apps/desktop/src/store
resource: agentmemory://observation/obs_mxiwt84z_9083e39747ce
tags: ["profile management", "session management", "Zustand atoms", "code search via grep", "search"]
timestamp: 2026-12-11T11:35:29.651754+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 4
confidence: 1
---
# Summary

A terminal grep search located key profile and session management exports across three store files in the Hermes desktop app. It identified profile state atoms and functions in profile.ts, session-moving logic in projects.ts, and session tile closing logic in session-states.ts with multiple call sites.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent/apps/desktop/src/store with exit code 0
- profile.ts: normalizeProfileKey at line 61, profileLabel at line 82, $profiles atom at line 95, $profilesByConnection atom at line 105, refreshProfiles at line 160
- projects.ts: moveSessionToProfile at line 997
- session-states.ts: closeSessionTile at line 2520, referenced at lines 2560, 2565, 2571, and 2983

## Concepts
- profile management
- session management
- Zustand atoms
- code search via grep

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/profile.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/session-states.ts`

_Importance: 4 · Confidence: 1_
