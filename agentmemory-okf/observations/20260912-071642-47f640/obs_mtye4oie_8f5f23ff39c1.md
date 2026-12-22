---
type: CommandRun
title: Found $selectedStoredSessionId atom definition
description: grep search in desktop app store directory
resource: agentmemory://observation/obs_mtye4oie_8f5f23ff39c1
tags: ["Zustand / nano stores atom", "client-side session state", "commandrun"]
timestamp: 2026-09-12T12:58:00.849304+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 4
confidence: 1
---
# Summary

A terminal grep located the $selectedStoredSessionId atom declaration in session.ts. It is a nullable string atom initialized to null, with no evident persistence mechanism attached in the matched results. This identifies where the selected stored session ID state lives in the desktop app's state layer.

## Facts
- Searched ~/.hermes/hermes-agent/apps/desktop/src/store/*.ts for selectedStoredSessionId with persistence-related terms
- Definition found at ./store/session.ts line 838: export const $selectedStoredSessionId = atom<string | null>(null)
- No matches for persist/writeJson/readJson/localStorage in the filtered grep results
- The atom uses the $ prefix convention, indicating a nano stores style reactive atom

## Concepts
- Zustand / nano stores atom
- client-side session state

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/store/session.ts`

_Importance: 4 · Confidence: 1_
