---
type: FileRead
title: Read projects.ts store: projectNameForCwd and followActiveSessionCwd
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts lines 310-369
resource: agentmemory://observation/obs_msabts2c_5f07d3c68107
tags: ["project tree cwd matching", "session cwd relocation following", "desktop store state management", "fileread"]
timestamp: 2026-08-01T12:07:22.448836+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 4
confidence: 1
---
# Summary

Read lines 310-369 of the desktop projects store, revealing two key functions: projectNameForCwd resolves a workspace label by finding the longest matching named project path (excluding auto-projects and Home), and followActiveSessionCwd handles when a terminal session relocates its cwd by refreshing project data and re-anchoring the view. This shows desktop and TUI keep session naming identical by both resolving projects.db rows without threading per-session copies.

## Facts
- File has 1215 total lines, 41292 bytes; read was truncated at line 369
- projectNameForCwd(cwd) returns the display name of the explicit named project owning cwd via longest path match, or null
- It skips auto-projects and the synthetic Home bucket, matching backend _project_info_for_cwd which only resolves projects.db rows
- It checks project.path plus all repo paths and group paths, using underPath(p, target) with longest match winning
- followActiveSessionCwd(cwd) handles agent self-relocation by refreshing projects and tree, then resolving projectId via projectIdForCwd
- followActiveSessionCwd is gated by caller on a real same-session cwd move, not plain session switches

## Concepts
- project tree cwd matching
- session cwd relocation following
- desktop store state management

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/store/projects.ts`

_Importance: 4 · Confidence: 1_
