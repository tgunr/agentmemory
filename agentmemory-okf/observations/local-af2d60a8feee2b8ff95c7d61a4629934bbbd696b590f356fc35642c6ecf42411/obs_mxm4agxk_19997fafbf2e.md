---
type: Search
title: Grep search for archive and reveal functions in project-menu.tsx
description: Searched apps/desktop/src/app/chat/sidebar/projects/project-menu.tsx for archiveProject, archiveItem, revealPath
resource: agentmemory://observation/obs_mxm4agxk_19997fafbf2e
tags: ["project archive", "sidebar menu", "grep search", "TypeScript React component", "search"]
timestamp: 2026-12-13T17:28:10.040981+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 3
confidence: 1
---
# Summary

The agent ran a grep command to locate all usages of archiveProject, archiveItem, and revealPath in the project sidebar menu component. The search returned 11 matches, showing these functions are used in import declarations, function definitions, menu action items, and render calls throughout the file. This helps understand how project archiving and path revealing are wired into the UI.

## Facts
- Command: grep -n "archiveProject|archiveItem|revealPath" in project-menu.tsx
- File path: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/project-menu.tsx
- archiveProject found at lines 28, 33, 105, 111
- revealPath found at line 162
- archiveItem found at lines 201, 217, 253, 339, 386, 423
- Exit code 0, no error, duration 92ms

## Concepts
- project archive
- sidebar menu
- grep search
- TypeScript React component

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/project-menu.tsx`

_Importance: 3 · Confidence: 1_
