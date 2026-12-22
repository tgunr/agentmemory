---
type: CommandRun
title: Grep search for project menu UI actions
description: Searched project-menu.tsx for label/add-folder/remove/dialog/open patterns
resource: agentmemory://observation/obs_mxyhb8ee_443831d8f234
tags: ["context menu", "project sidebar", "UI actions", "grep search", "commandrun"]
timestamp: 2026-12-22T09:05:54.758917+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 3
confidence: 1
---
# Summary

Searched the project sidebar menu component for UI strings and action handlers related to labels, folder management, removal, dialogs, and open states. The output reveals the project context menu structure with add-folder, rename, and delete actions, plus a delete confirmation dialog. This is exploration of the existing project menu implementation.

## Facts
- Command: grep -n "label\|add-folder\|remove\|dialog\|open" projects/project-menu.tsx | head -60
- Working directory: ~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar
- Exit code: 0, status: ok, duration 100ms
- Found menu actions: openProjectAddFolder, openProjectRename, removeAuto (destructive remove)
- Context menu items include rename, add-folder, delete/remove, reveal, copyPath, clear active, set active
- Delete dialog title: `${p.menuDelete} "${project.label}"?`

## Concepts
- context menu
- project sidebar
- UI actions
- grep search

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/project-menu.tsx`

_Importance: 3 · Confidence: 1_
