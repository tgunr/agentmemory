---
type: FileRead
title: Read use-statusbar-items.tsx
description: Inspecting status bar menu item logic
resource: agentmemory://observation/obs_mwvb9fvg_fea1ac99ca80
tags: ["React hooks", "status bar implementation", "workspace management", "conditional UI rendering", "fileread"]
timestamp: 2026-11-24T23:13:32.572845+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 3
confidence: 1
---
# Summary

The agent read a portion of the use-statusbar-items.tsx hook to understand how workspace paths are formatted and how the status bar menu handles remote vs local workspace file revelation.

## Facts
- File contains logic for workspace path display and menu items in the status bar.
- Menu includes options for changing workspace, copying path, and revealing files.
- Logic conditionally shows 'reveal-workspace-finder' based on 'focusedWorkspaceRemote' and 'offerLocalReveal' flags.
- Uses helper functions: pathLeaf, displayPath, copyFilePath, revealFile, and revealFileInTree.

## Concepts
- React hooks
- status bar implementation
- workspace management
- conditional UI rendering

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 3 · Confidence: 1_
