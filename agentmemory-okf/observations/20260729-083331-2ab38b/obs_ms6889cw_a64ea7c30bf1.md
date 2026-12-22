---
type: file_edit
title: Add clearFinishedSessionsForProfile calls to profile selection functions
description: profile.ts — selectProfile and newSessionInProfile
resource: agentmemory://observation/obs_ms6889cw_a64ea7c30bf1
tags: ["profile state management", "finished session pulses", "Svelte stores", "file_edit"]
timestamp: 2026-07-29T15:15:34.877137+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 5
confidence: 1
---
# Summary

A patch modified two exported functions in profile.ts so that finished-session pulses are acknowledged when a profile is switched to or when a new session is started in a profile. selectProfile clears finished pulses before conditionally requesting a fresh session; newSessionInProfile does the same while deliberately leaving $showAllProfiles untouched to preserve the All profiles browse view.

## Facts
- Patched /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/profile.ts
- Added clearFinishedSessionsForProfile(target) to selectProfile after $newChatProfile.set(target)
- Added clearFinishedSessionsForProfile(target) to newSessionInProfile after requestFreshSession()
- Patch applied successfully; lint skipped because LSP handles .ts files

## Concepts
- profile state management
- finished session pulses
- Svelte stores

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/profile.ts`

_Importance: 5 · Confidence: 1_
