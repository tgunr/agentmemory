---
type: CommandRun
title: Grep confirms kanban present in desktop routes and plugin
description: Terminal search across app/routes.ts, plugins/kanban/plugin.tsx, app/command-center/index.tsx
resource: agentmemory://observation/obs_msg57bz5_990e0f445cd7
tags: ["kanban plugin", "desktop app routing", "sidebar navigation registration", "commandrun"]
timestamp: 2026-08-05T13:48:34.520134+00:00
source: agentmemory
session_id: 20260805_083703_22c4bd
importance: 4
confidence: 1
---
# Summary

A terminal grep searched the Hermes desktop app source for todo/kanban/tasks references. routes.ts mentions /kanban as a path example, and plugins/kanban/plugin.tsx confirms the Kanban plugin is present, registering sidebar navigation and task commands. The command-center index.tsx has no related references.

## Facts
- app/routes.ts line 86 references `/kanban` as an absolute path example with no params
- plugins/kanban/plugin.tsx exists and registers Kanban with board columns containing tasks (running, ready)
- kanban plugin sidebar nav item has codicon 'project', label 'Kanban', path '/kanban'
- app/command-center/index.tsx has no matches for todo/task/kanban/command-center

## Concepts
- kanban plugin
- desktop app routing
- sidebar navigation registration

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/routes.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/plugins/kanban/plugin.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/command-center/index.tsx`

_Importance: 4 · Confidence: 1_
