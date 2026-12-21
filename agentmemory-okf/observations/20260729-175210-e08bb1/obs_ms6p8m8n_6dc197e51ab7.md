---
type: Search
title: Locate lastSessionId persistence key in desktop session store
description: grep of src/store/session.ts for hermes.desktop.lastSessionId
resource: agentmemory://observation/obs_ms6p8m8n_6dc197e51ab7
tags: ["session persistence", "desktop app state store", "session restore on relaunch", "stored vs runtime id", "search"]
timestamp: 2026-07-29T23:11:45.043187+00:00
source: agentmemory
session_id: 20260729_175210_e08bb1
importance: 3
confidence: 1
---
# Summary

The agent searched the desktop app's session store for the lastSessionId persistence key to understand how the previously open chat is restored on relaunch. It confirmed the key constant and the getter/setter helpers that persist a stored-id session reference into persisted string storage.

## Facts
- File: ~/.hermes/hermes-agent/apps/desktop/src/store/session.ts
- Line 38 defines: const LAST_SESSION_KEY = 'hermes.desktop.lastSessionId'
- Comment (lines 36-37) explains the key stores the last chat the user had open so a relaunch lands back on it instead of an empty new-chat.
- The stored id (not runtime id) is used because the route is keyed by stored id.
- Line 40: export const getRememberedSessionId = (): null | string => storedString(LAST_SESSION_KEY)
- Line 41: export const setRememberedSessionId = (id: null | string) => persistString(LAST_SESSION_KEY, id)
- Line 34: export type ComposerModelSource = 'default' | 'manual' | (truncated)
- Line 43: let configuredDefaultProjectDir = ''
- grep exit_code 0, no errors

## Concepts
- session persistence
- desktop app state store
- session restore on relaunch
- stored vs runtime id

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/session.ts`

_Importance: 3 · Confidence: 1_
