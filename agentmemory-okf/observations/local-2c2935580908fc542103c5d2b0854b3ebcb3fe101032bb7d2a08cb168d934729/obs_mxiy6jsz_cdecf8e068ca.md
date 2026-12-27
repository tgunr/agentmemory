---
type: CommandRun
title: Grep for hidden logic in use-statusbar-items.tsx
description: Searched ~/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx for visibility conditions
resource: agentmemory://observation/obs_mxiy6jsz_cdecf8e068ca
tags: ["status bar items visibility logic", "buildProjectHierarchyMenuItems", "hidden condition pattern", "commandrun"]
timestamp: 2026-12-11T12:13:50.915349+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 3
confidence: 1
---
# Summary

Searched the statusbar items hook file for visibility/hidden logic and the project hierarchy menu builder. Found buildProjectHierarchyMenuItems defined at line 225 and invoked at line 800, along with multiple hidden condition patterns spread across lines 133-929, indicating extensive conditional visibility logic in the status bar.

## Facts
- Command: grep -n "hidden:\|buildProjectHierarchyMenuItems" apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx | head
- buildProjectHierarchyMenuItems function defined at line 225
- buildProjectHierarchyMenuItems called at line 800 with (profileProjectTree, currentProjectId, enterProject)
- hidden: conditions found at lines 133, 720, 728, 736, 769, 784, 878, 929
- Exit code 0, no error

## Concepts
- status bar items visibility logic
- buildProjectHierarchyMenuItems
- hidden condition pattern

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 3 · Confidence: 1_
