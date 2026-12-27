---
type: CommandRun
title: Searched for project references and listed desktop plugins
description: Hermes desktop app: grep for "project" in plugins/shell, then ls src/plugins/
resource: agentmemory://observation/obs_mv2p05o3_5a9f6bc01a27
tags: ["plugin architecture", "grep file search", "monorepo plugin structure", "commandrun"]
timestamp: 2026-10-10T17:53:12.624556+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 3
confidence: 1
---
# Summary

A terminal command searched the Hermes desktop app for files referencing "project" within src/plugins/ and src/app/shell/, then listed the available plugin directories. The search surfaced project-related code primarily in the kanban and hermes-bots plugins, revealing the plugin package structure and helping locate where project concepts are implemented.

## Facts
- Command ran in /Users/davec/.hermes/hermes-agent/apps/desktop
- Grep found 20 files containing "project" across src/plugins/kanban and src/plugins/hermes-bots
- Matching kanban files include board-switcher.tsx, drawer.tsx, api.ts, plugin.tsx, board.tsx, types.ts, i18n.ts, and test files
- Matching hermes-bots files include data.ts, group-membership.ts, group-chat.ts, plugin.tsx, and multiple test files
- src/plugins/radio/README.md also matched the "project" search
- Plugin directories under src/plugins/: README.md, hello-runtime, hermes-bots, kanban, radio

## Concepts
- plugin architecture
- grep file search
- monorepo plugin structure

## Files
- `src/plugins/kanban/plugin.tsx`
- `src/plugins/kanban/board.tsx`
- `src/plugins/kanban/api.ts`
- `src/plugins/hermes-bots/plugin.tsx`
- `src/plugins/hermes-bots/data.ts`
- `src/plugins/hermes-bots/group-chat.ts`
- `src/plugins/radio/README.md`
- `src/plugins/`

_Importance: 3 · Confidence: 1_
