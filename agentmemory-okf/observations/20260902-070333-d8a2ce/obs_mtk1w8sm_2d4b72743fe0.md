---
type: CommandRun
title: Check git status of hermes-agent repository
description: Inspecting uncommitted changes in the agent codebase
resource: agentmemory://observation/obs_mtk1w8sm_2d4b72743fe0
tags: ["git status", "monorepo", "React components", "Python tools", "commandrun"]
timestamp: 2026-09-02T12:06:45.379322+00:00
source: agentmemory
session_id: 20260902_070333_d8a2ce
importance: 3
confidence: 1
---
# Summary

The agent ran a git status command to identify pending changes in the hermes-agent repository. Several files in the desktop application's chat sidebar and shell hooks, as well as a Python method tool, have unsaved modifications.

## Facts
- Repository location: ~/.hermes/hermes-agent
- Modified files: apps/desktop/src/app/chat/sidebar/connection-switcher.tsx
- Modified files: apps/desktop/src/app/chat/sidebar/index.tsx
- Modified files: apps/desktop/src/app/chat/sidebar/profile-switcher.tsx
- Modified files: apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx
- Modified files: tui_gateway/methods_tools.py

## Concepts
- git status
- monorepo
- React components
- Python tools

## Files
- `apps/desktop/src/app/chat/sidebar/connection-switcher.tsx`
- `apps/desktop/src/app/chat/sidebar/index.tsx`
- `apps/desktop/src/app/chat/sidebar/profile-switcher.tsx`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `tui_gateway/methods_tools.py`

_Importance: 3 · Confidence: 1_
