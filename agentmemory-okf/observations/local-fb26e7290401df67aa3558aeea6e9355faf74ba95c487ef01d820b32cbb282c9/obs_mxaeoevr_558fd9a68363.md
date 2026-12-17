---
type: FileRead
title: Read use-statusbar-items hook
description: Inspecting status bar item definitions in the desktop shell
resource: agentmemory://observation/obs_mxaeoevr_558fd9a68363
tags: ["React hooks", "status bar UI", "conditional rendering", "Tailwind CSS", "fileread"]
timestamp: 2026-12-05T12:45:42.615468+00:00
source: agentmemory
session_id: local-fb26e7290401df67aa3558aeea6e9355faf74ba95c487ef01d820b32cbb282c9
importance: 3
confidence: 1
---
# Summary

The agent read a portion of the use-statusbar-items hook to understand how the status bar UI elements are constructed. This provides context on how workspace, projects, and agent execution states are represented in the UI.

## Facts
- File: /Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- The hook defines status bar elements including workspace finder, project tree, agents status, and cron.
- Agents status item shows different icons/colors based on subagent state (running vs failed).
- The status bar items use Codicon components and Tailwind CSS classes (cn utility).

## Concepts
- React hooks
- status bar UI
- conditional rendering
- Tailwind CSS

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 3 · Confidence: 1_
