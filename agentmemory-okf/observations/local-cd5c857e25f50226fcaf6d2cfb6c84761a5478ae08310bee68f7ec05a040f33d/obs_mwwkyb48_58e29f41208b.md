---
type: FileRead
title: Read ProjectDialog Component
description: Inspecting the React component for managing project creation and renaming
resource: agentmemory://observation/obs_mwwkyb48_58e29f41208b
tags: ["React component", "Nanostores", "Dialog pattern", "Drag and drop placement", "i18n localization", "fileread"]
timestamp: 2026-11-25T20:32:35.528272+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 4
confidence: 1
---
# Summary

The user read the implementation of ProjectDialog to understand how project lifecycle operations (creation, renaming, folder addition) are handled. This component acts as a central UI hub for project management within the sidebar, driven by Nanostores.

## Facts
- Component uses @nanostores/react for state management via $projectDialog atom.
- Supports multiple modes: 'create', 'rename', and 'add-folder'.
- Handles drag-and-drop placement via $newProjectDropPlacement.
- Uses i18n for localized strings (t.sidebar.projects).
- Integrates with project-idea-templates for AI-driven idea generation.

## Concepts
- React component
- Nanostores
- Dialog pattern
- Drag and drop placement
- i18n localization

## Files
- `/Users/davec/.hermes/.git/modules/hermes-agent/.worktrees/merge-project/apps/desktop/src/app/chat/sidebar/project-dialog.tsx`

_Importance: 4 · Confidence: 1_
