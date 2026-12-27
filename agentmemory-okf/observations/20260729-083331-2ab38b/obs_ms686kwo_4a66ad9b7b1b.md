---
type: FileRead
title: Read profile.ts lines 330-379
description: Profile switching and session bootstrap functions
resource: agentmemory://observation/obs_ms686kwo_4a66ad9b7b1b
tags: ["profile management", "state store", "nanostores", "fileread"]
timestamp: 2026-07-29T15:14:16.525425+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 2
confidence: 1
---
# Summary

Inspected the profile store section implementing profile selection, new-session-in-profile, show-all toggle, and hotkey-driven ordered profile key navigation. These functions coordinate $showAllProfiles, $newChatProfile, gateway profile switching, and fresh session requests.

## Facts
- selectProfile(name): normalizes key, sets $showAllProfiles false and $newChatProfile to target, requests fresh session if switching, ensures gateway profile
- newSessionInProfile(name): sets $newChatProfile without toggling show-all, requests fresh session, ensures gateway profile
- setShowAllProfiles and toggleShowAllProfiles mutate $showAllProfiles
- orderedProfileKeys() returns [default, ...named profiles in rail order] from $profiles
- File is 442 lines total; read truncated at line 379

## Concepts
- profile management
- state store
- nanostores

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/profile.ts`

_Importance: 2 · Confidence: 1_
