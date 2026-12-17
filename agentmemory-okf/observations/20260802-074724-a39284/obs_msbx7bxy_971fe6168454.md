---
type: FileRead
title: Read session utility functions
description: Examining resolveStoredSession implementation
resource: agentmemory://observation/obs_msbx7bxy_971fe6168454
tags: ["session management", "multi-profile support", "caching strategy", "cross-profile probe", "fileread"]
timestamp: 2026-08-02T14:53:32.847750+00:00
source: agentmemory
session_id: 20260802_074724_a39284
importance: 5
confidence: 1
---
# Summary

The user is inspecting the session resolution logic in the desktop application. This function is critical for handling cross-profile session resumption and ensuring sessions are correctly mapped to their owning profiles.

## Facts
- resolveStoredSession attempts to find a session by ID using a tiered lookup strategy.
- Tier 1: Check local cache via $sessions if it matches the stored ID and profile requirements.
- Tier 2: Direct backend lookup via getSession(storedSessionId) for single-profile or active-profile sessions.
- Tier 3: Multi-profile probe; iterates through other profiles to find the session if not on the active profile.
- Uses $profiles, $sessions, and $activeGatewayProfile for state management.

## Concepts
- session management
- multi-profile support
- caching strategy
- cross-profile probe

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/session/hooks/use-session-actions/utils.ts`

_Importance: 5 · Confidence: 1_
