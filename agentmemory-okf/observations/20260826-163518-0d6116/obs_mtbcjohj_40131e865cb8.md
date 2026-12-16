---
type: FileRead
title: Read classification logic documentation
description: Inspecting ~/.config/kilo/command/classify.md
resource: agentmemory://observation/obs_mtbcjohj_40131e865cb8
tags: ["MCP server orchestration", "intent classification", "on-device FM router", "command automation", "fileread"]
timestamp: 2026-08-27T09:54:59.370385+00:00
source: agentmemory
session_id: 20260826_163518_0d6116
importance: 5
confidence: 1
---
# Summary

The agent retrieved the configuration and logic for the `/classify` command. This command routes user prompts through a local FM router to suggest and configure specific MCP servers based on intent.

## Facts
- The `/classify` command uses an on-device FM classifier via `~/.kilo/bin/fm_router`
- Classifier labels include: redmine, git, desktop-commander, brave-search, basic-memory, context7, sequential-thinking, apple
- Confidence threshold for warning is 0.8
- Classification results are used to automatically enable/disable MCP servers via `/mcps`

## Concepts
- MCP server orchestration
- intent classification
- on-device FM router
- command automation

## Files
- `~/.config/kilo/command/classify.md`

_Importance: 5 · Confidence: 1_
