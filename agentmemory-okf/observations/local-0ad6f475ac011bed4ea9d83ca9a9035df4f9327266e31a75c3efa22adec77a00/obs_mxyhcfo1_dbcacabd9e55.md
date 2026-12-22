---
type: FileRead
title: Read project-dialog.tsx component source
description: Sidebar project dialog in Hermes desktop app
resource: agentmemory://observation/obs_mxyhcfo1_dbcacabd9e55
tags: ["React component", "nanostores state management", "project dialog", "desktop app sidebar", "fileread"]
timestamp: 2026-12-22T09:06:50.833516+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 3
confidence: 1
---
# Summary

A file read retrieved the source of ProjectDialog.tsx, a React component that renders a single mounted dialog for project creation, renaming, and folder addition. It uses nanostores for global dialog state and local React state for form fields, with drag-based placement support. This reveals the dialog architecture and state management pattern for project flows in the desktop sidebar.

## Facts
- Tool read_file executed on /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dialog.tsx
- Read completed successfully in 16ms with no errors
- Component ProjectDialog manages create/rename/add-folder flows driven by nanostore $projectDialog atom
- Uses local state for name, folders, idea, templates, generatingIdea, and submitting flags
- Handles drop placement via $newProjectDropPlacement for drag-to-place project creation
- Imports project store actions including createProject, renameProject, addProjectFolders, pickProjectFolders

## Concepts
- React component
- nanostores state management
- project dialog
- desktop app sidebar

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-dialog.tsx`

_Importance: 3 · Confidence: 1_
