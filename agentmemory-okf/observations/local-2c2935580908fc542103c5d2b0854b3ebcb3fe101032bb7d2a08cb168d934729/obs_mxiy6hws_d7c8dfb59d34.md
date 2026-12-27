---
type: CommandRun
title: Failed grep search in use-statusbar-items.tsx
description: Terminal command returned exit code 1, no matches found
resource: agentmemory://observation/obs_mxiy6hws_d7c8dfb59d34
tags: ["grep command", "statusbar items hook", "TypeScript file search", "commandrun"]
timestamp: 2026-12-11T12:13:48.460938+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 3
confidence: 1
---
# Summary

A terminal grep command attempted to locate a specific code pattern related to statusbar visibility and project hierarchy menu items in use-statusbar-items.tsx. The search returned no matches (exit code 1), indicating the pattern does not exist in the file, which may be relevant to debugging statusbar rendering logic.

## Facts
- Command searched for pattern "hidden: !sessionsShowing || projectTree.length === 0||buildProjectHierarchyMenuItems(projectTree, currentProjectId, enterProject)"
- Target file: apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx under ~/.hermes/hermes-agent
- Execution duration: 162ms; exit code: 1; empty output
- Task ID: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729

## Concepts
- grep command
- statusbar items hook
- TypeScript file search

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`

_Importance: 3 · Confidence: 1_
