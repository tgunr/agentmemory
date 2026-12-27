---
type: CommandRun
title: Session storage key constants found in session.ts
description: grep for LAST_SESSION_KEY, LAST_ROUTE_KEY, profileNavigationKey in store/session.ts
resource: agentmemory://observation/obs_mtye5bqu_29e38bcf8003
tags: ["session persistence", "localStorage keys", "profile-scoped storage", "commandrun"]
timestamp: 2026-09-12T12:58:30.958556+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 3
confidence: 1
---
# Summary

Searched session.ts for session persistence key constants. Found LAST_SESSION_KEY ('hermes.desktop.lastSessionId'), LAST_ROUTE_KEY ('hermes.desktop.lastRoute'), and a profileNavigationKey helper function. These keys are used for storing and clearing session IDs and route paths, with profile-scoped variants used for persisting per-profile session state.

## Facts
- File path: ~/.hermes/hermes-agent/apps/desktop/src/store/session.ts
- Line 82: const LAST_SESSION_KEY = 'hermes.desktop.lastSessionId'
- Line 83: const LAST_ROUTE_KEY = 'hermes.desktop.lastRoute'
- Line 85: function profileNavigationKey(base: string, profile: string): string
- Keys used at lines 105, 121-126 for session cleanup; lines 138, 143, 246, 251 for profile-scoped storage
- grep exit code 0, no errors

## Concepts
- session persistence
- localStorage keys
- profile-scoped storage

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/session.ts`

_Importance: 3 · Confidence: 1_
