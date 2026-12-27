---
type: FileRead
title: Inspect project-dialog.tsx structure and folder-related code
description: Surveyed 359-line dialog component for project folder management flows
resource: agentmemory://observation/obs_mxyhb3rd_485caf451e1d
tags: ["React component", "project dialog", "folder management", "multi-select", "fileread"]
timestamp: 2026-12-22T09:05:48.745648+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 3
confidence: 1
---
# Summary

Inspected the project dialog component to understand existing folder add/remove/rename flows. The file already implements multi-select folder picking, immediate submission in add-folder mode, accumulated deduped folders in create mode, and per-folder removal. This establishes the baseline before making further edits.

## Facts
- File: ~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dialog.tsx (359 lines)
- Component supports three modes: 'create', 'rename', 'add-folder'
- Uses addProjectFolders and pickProjectFolders store actions; folders held in local useState
- In add-folder mode, picked folders are submitted immediately via runSubmit(() => addProjectFolders(projectId, picked))
- In create mode, picked folders accumulate into local state (deduped) and can be removed by filter
- Creation requires a non-empty name and at least one folder
- UI renders folder list with remove buttons, an add-folder button, and mode-specific submit controls

## Concepts
- React component
- project dialog
- folder management
- multi-select

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dialog.tsx`

_Importance: 3 · Confidence: 1_
