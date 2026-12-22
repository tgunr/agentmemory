---
type: CommandRun
title: Inspected statusbar-prefs.ts layout and visibility functions
description: Ran in Hermes desktop app; asar grep returned no session-context matches
resource: agentmemory://observation/obs_mv2qev42_e2d73775ef3d
tags: ["statusbar preferences", "Electron asar archive", "observable store with $ prefix", "commandrun"]
timestamp: 2026-10-10T18:32:38.399256+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 4
confidence: 1
---
# Summary

Inspected the statusbar preference store to confirm how the bar's hidden-item layout is reset and how visibility is toggled. The asar archive search for session-context markers found nothing, while the source grep confirmed resetStatusbarLayout (line 104) restores default hidden IDs and toggleStatusbarVisible (line 27) flips the visible flag.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent/apps/desktop
- File src/store/statusbar-prefs.ts contains export function resetStatusbarLayout() at line 104
- resetStatusbarLayout sets $statusbarHiddenIds to [...STATUSBAR_HIDDEN_BY_DEFAULT]
- File contains export function toggleStatusbarVisible() at line 27 toggling $statusbarVisible
- asar list grep for session-context-rail|store/session-context returned no matches before the echo marker
- Command exit code: 0

## Concepts
- statusbar preferences
- Electron asar archive
- observable store with $ prefix

## Files
- `src/store/statusbar-prefs.ts`

_Importance: 4 · Confidence: 1_
