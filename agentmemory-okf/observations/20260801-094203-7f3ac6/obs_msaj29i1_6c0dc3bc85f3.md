---
type: FileRead
title: Read projects.ts store implementation
description: Inspecting project resolution and session management logic
resource: agentmemory://observation/obs_msaj29i1_6c0dc3bc85f3
tags: ["project resolution", "session management", "cwd mapping", "state management", "fileread"]
timestamp: 2026-08-01T15:29:55.577253+00:00
source: agentmemory
session_id: 20260801_094203_7f3ac6
importance: 5
confidence: 1
---
# Summary

The user is examining the project management logic in the desktop store. The code defines how the application maps a directory path to a specific project label and how it handles session transitions when an agent changes its working directory.

## Facts
- projectNameForCwd resolves project labels based on the current working directory (cwd) against $projectTree.
- projectNameForCwd skips projects marked as isAuto or isNoProject to allow fallback to cwd-leaf labels.
- followActiveSessionCwd handles agent relocation by refreshing projects and the project tree, then updating the sidebar to grouped mode if a project is identified.
- The logic ensures alignment between desktop/TUI and backend _project_info_for_cwd behavior.

## Concepts
- project resolution
- session management
- cwd mapping
- state management

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 5 · Confidence: 1_
