---
type: CommandRun
title: Inspecting sidebar project tree and connection display types
description: grep of TypeScript interfaces in the Hermes desktop app source
resource: agentmemory://observation/obs_muo2hvq6_31ecae8b202f
tags: ["TypeScript interfaces", "sidebar project tree", "connection display sorting", "Hermes desktop app", "commandrun"]
timestamp: 2026-09-30T12:14:21.914612+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 2
confidence: 1
---
# Summary

The agent ran grep commands to map TypeScript type definitions for the sidebar project tree and connection display in the Hermes desktop app. This establishes the data shapes needed before editing or adding logic around project/worktree grouping and connection ordering. The source is under ~/.hermes/hermes-agent/apps/desktop.

## Facts
- SidebarProjectTree (workspace-groups.ts:54) fields: id, label, path (null|string), optional color/icon/archived/isAuto/isNoProject, repos: SidebarWorkspaceTree[], sessionCount, totalTokens?, totalCostUsd?, lastActive?
- isAuto marks a git repo root promoted automatically (not a user projects.db row) and is deletable; isNoProject marks the synthetic "Home" bucket with no folder, so its single lane only carries session rows
- ProjectInfo (src/types/hermes.ts:1143) includes id, slug, name, description|null, icon|null, color|null, board_slug|null, primary_path|null, archived, created_at, folders: ProjectFolder[]
- connection-display.ts exports CONNECTION_SEARCH_THRESHOLD=8, sortConnectionsForDisplay<T extends Pick<DesktopRegistryConnection, 'id' | 'kind' | 'label'>>, connectionMatchesQuery, connectionEndpoint(connection): null|string, and connectionTooltip(connection): string

## Concepts
- TypeScript interfaces
- sidebar project tree
- connection display sorting
- Hermes desktop app

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/types/hermes.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/lib/connection-display.ts`

_Importance: 2 · Confidence: 1_
