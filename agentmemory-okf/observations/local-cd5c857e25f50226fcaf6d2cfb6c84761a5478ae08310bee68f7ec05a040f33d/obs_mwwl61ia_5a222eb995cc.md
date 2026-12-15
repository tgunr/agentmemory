---
type: FileRead
title: Read overview-row.tsx snippet
description: Inspecting project row implementation in desktop sidebar
resource: agentmemory://observation/obs_mwwl61ia_5a222eb995cc
tags: ["React drag and drop", "Pointer events", "Sidebar UI", "Event delegation", "fileread"]
timestamp: 2026-11-25T20:38:36.322202+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 3
confidence: 1
---
# Summary

The user inspected a specific range of lines in the project overview row component. This component manages complex interaction logic for project selection, session splitting via drag-and-drop, and reordering behaviors.

## Facts
- File path: apps/desktop/src/app/chat/sidebar/projects/overview-row.tsx
- The component handles project menu interaction, workspace add buttons, and drag-and-drop session creation.
- Uses `onPointerDown` to manage drag handles and prevent interference with menu/dialog portals using `shellOwnsPress`.
- Implements visual cues for dragging via `session-drag.ts` rather than React state for performance.

## Concepts
- React drag and drop
- Pointer events
- Sidebar UI
- Event delegation

## Files
- `apps/desktop/src/app/chat/sidebar/projects/overview-row.tsx`

_Importance: 3 · Confidence: 1_
