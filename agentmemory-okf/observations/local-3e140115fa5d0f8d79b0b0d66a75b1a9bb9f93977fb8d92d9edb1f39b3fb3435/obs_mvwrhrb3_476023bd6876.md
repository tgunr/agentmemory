---
type: CommandRun
title: Inspect Hermes LevelDB local storage for workspace and project keys
description: executed terminal command listing LevelDB files and grepping for project/workspace/sidebar strings
resource: agentmemory://observation/obs_mvwrhrb3_476023bd6876
tags: ["LevelDB local storage inspection", "Hermes workspace configuration", "project path recovery", "sidebar/UI state persistence", "commandrun"]
timestamp: 2026-10-31T18:55:58.330537+00:00
source: agentmemory
session_id: local-3e140115fa5d0f8d79b0b0d66a75b1a9bb9f93977fb8d92d9edb1f39b3fb3435
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to list and search Hermes' LevelDB local storage files for keys related to projects, workspaces, scopes, and sidebar. The output revealed stored project paths including CarltonCrafted and uv, workspace cwd settings, agent grouping keys, and UI layout state including open panes and sidebar status. This matters because it exposes persistent workspace configuration and user project context stored locally by the Hermes agent.

## Facts
- Path inspected: ~/Library/Application Support/Hermes/Local Storage/leveldb/
- LevelDB files found: 012640.ldb, 012641.ldb, 036654.ldb, 036656.ldb, 036657.log, 036658.ldb, CURRENT
- Project path discovered: /Volumes/projects/CarltonCrafted/ and /projects/uv/
- Workspace configuration keys found: hermes.desktop.agentsGroupedByWorkspace, hermes.desktop.workspace-cwd, PyoutModeScopes.v1
- Sidebar/layout state found: chat-sidebar open=true, split layout with panes sessions, workspace, review, terminal, preview, hermes-bots:routines, files

## Concepts
- LevelDB local storage inspection
- Hermes workspace configuration
- project path recovery
- sidebar/UI state persistence

## Files
- `~/Library/Application Support/Hermes/Local Storage/leveldb/`

_Importance: 5 · Confidence: 1_
