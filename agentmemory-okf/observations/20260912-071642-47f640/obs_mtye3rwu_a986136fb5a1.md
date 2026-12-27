---
type: FileRead
title: Read session-states.ts computed session tracking logic
description: Lines 1890-1990 of desktop app store
resource: agentmemory://observation/obs_mtye3rwu_a986136fb5a1
tags: ["session state management", "computed state atoms", "Bot Mode tile focus bug #96062", "workspace navigation homing", "fileread"]
timestamp: 2026-09-12T12:57:18.602999+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

Read the session state tracking logic from session-states.ts, focusing on computed atoms for focused session ID, open session IDs, focused runtime ID, and a helper that determines whether primary navigation should home focus to the workspace. The code includes a Bot Mode-specific workaround for issue #96062 where bot chats opening as tiles caused the focused session to appear null.

## Facts
- File: ~/.hermes/hermes-agent/apps/desktop/src/store/session-states.ts
- $focusedStoredSessionId computed tracks focused session via interaction tracker zone, falling back to primary selection; Bot Mode uses main zone active tile to fix #96062
- $openStoredSessionIds computed aggregates selected id plus all tile stored session IDs for sidebar highlighting
- $focusedRuntimeId computed resolves runtime id from focused tile or primary active session
- selectionHomesToWorkspace function prevents primary navigation from yanking stacked tiles when selected id is already an open tile
- Bot Mode bug #96062: clicking bot chat roster row caused null focused edge, releasing chat open claim and jumping to list

## Concepts
- session state management
- computed state atoms
- Bot Mode tile focus bug #96062
- workspace navigation homing

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/session-states.ts`

_Importance: 5 · Confidence: 1_
