---
type: FileRead
title: Read Project Menu Component
description: Exploring sidebar project management logic
resource: agentmemory://observation/obs_mwi2n8p8_e10ae3272e10
tags: ["React component", "Nanostores", "Context Menu", "Undo pattern", "Sidebar management", "fileread"]
timestamp: 2026-11-15T16:51:19.621419+00:00
source: agentmemory
session_id: local-239b6a373b9f92d4ebaaaf727b1877f6ec9c3a0f72eeba2184fd3243dc426e32
importance: 4
confidence: 1
---
# Summary

The component manages the UI and logic for project entries in the sidebar, including context menus and dropdowns. It handles different lifecycles for auto-detected projects versus manually added projects.

## Facts
- File: project-menu.tsx handles project actions in the sidebar.
- Distinguishes between "auto projects" and "explicit projects".
- Uses Nanostores (@nanostores/react) for state management.
- Supports actions like archiveProject, deleteProject, dismissAutoProject, and restoreAutoProject.
- Implements an undo mechanism via notifications for hiding auto projects.

## Concepts
- React component
- Nanostores
- Context Menu
- Undo pattern
- Sidebar management

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/project-menu.tsx`

_Importance: 4 · Confidence: 1_
