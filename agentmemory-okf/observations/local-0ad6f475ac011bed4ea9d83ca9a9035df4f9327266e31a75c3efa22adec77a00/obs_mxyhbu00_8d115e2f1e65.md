---
type: CommandRun
title: Grep for project folder management functions in desktop app
description: Searched Hermes desktop src for add/remove folder and set primary project functions
resource: agentmemory://observation/obs_mxyhbu00_8d115e2f1e65
tags: ["project folder management", "addProjectFolder / addProjectFolders", "set primary project folder", "workspace settings sync", "commandrun"]
timestamp: 2026-12-22T09:06:22.752849+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 4
confidence: 1
---
# Summary

A terminal grep searched the Hermes desktop application source for project folder management functions (add, remove, set primary). The search located the core implementation in store/projects.ts (addProjectFolder and addProjectFolders), UI usage in project-dialog.tsx, a sync reference in portal-projects-sync.ts, and a related comment about set_primary in use-background-sync.ts. This helps map how project folders are added and synchronized across the desktop app.

## Facts
- Command: grep -rn "remove_folder|removeProjectFolder|set_primary|setProjectPrimary|add_folder|addProjectFolder" --include=*.ts --include=*.tsx . | grep -v ".test." | head -40
- Working directory: /Users/davec/.hermes/hermes-agent/apps/desktop/src
- Found addProjectFolders usage in ./app/chat/sidebar/project-dialog.tsx at lines 27 and 131
- Found addProjectFolder export in ./store/projects.ts at line 1531, called via 'projects.add_folder' at line 1569
- Found addProjectFolders(id, paths) export in ./store/projects.ts at line 1918, calling addProjectFolder per path at line 1931
- Found 'projects.add_folder' reference in ./store/portal-projects-sync.ts at line 1315
- Comment in ./app/contrib/hooks/use-background-sync.ts line 1590 mentions set_primary from workspace settings refreshing folder picker
- Command completed successfully with exit code 0, duration 2556ms, no errors

## Concepts
- project folder management
- addProjectFolder / addProjectFolders
- set primary project folder
- workspace settings sync

## Files
- `./app/chat/sidebar/project-dialog.tsx`
- `./app/contrib/hooks/use-background-sync.ts`
- `./store/projects.ts`
- `./store/portal-projects-sync.ts`

_Importance: 4 · Confidence: 1_
