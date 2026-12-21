---
type: CommandRun
title: Read project-menu.tsx sidebar component source
description: Terminal command: sed -n 1,140p app/chat/sidebar/projects/project-menu.tsx in hermes-agent desktop app
resource: agentmemory://observation/obs_mxw01ddk_7120e693da6e
tags: ["React component", "Nanostores state management", "Sidebar project menu", "TypeScript", "commandrun"]
timestamp: 2026-12-20T15:26:48.824645+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 3
confidence: 1
---
# Summary

A terminal command displayed the first 140 lines of project-menu.tsx, a React/TypeScript sidebar component in the hermes-agent desktop app. The file defines shared project action handlers for kebab and right-click menus, distinguishing auto projects (hide with undo) from explicit projects (delete, rename, add folder, set active). It uses Nanostores for state and Radix-style dropdown/popover primitives.

## Facts
- Tool: terminal, duration 97ms, status ok, no error
- File path: ~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/project-menu.tsx
- Component imports @nanostores/react (useStore), react useState, actions-menu, dropdown-menu, popover, i18n, desktop-fs utils, confirm/notifications/projects stores
- Implements useProjectActions hook handling remove/hide (auto projects), delete (explicit projects), rename, add folder, set active, and appearance
- Auto projects are dismissed (not file-deleted) with an 8000ms undo notification; explicit projects support rename/add folder/set active
- UI modeled on git GUIs (GitHub Desktop / GitKraken): reveal in file manager, copy path, remove from sidebar

## Concepts
- React component
- Nanostores state management
- Sidebar project menu
- TypeScript

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/project-menu.tsx`

_Importance: 3 · Confidence: 1_
