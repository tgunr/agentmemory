---
type: FileRead
title: Classify command: MCP server suggestion via FM classifier
description: Read ~/.config/kilo/command/classify.md
resource: agentmemory://observation/obs_mxvvwhc1_6549438ae6a8
tags: ["MCP server suggestion", "on-device FM classifier", "/classify command", "~/.kilo/bin/fm_router", "fileread"]
timestamp: 2026-12-20T13:31:02.202805+00:00
source: agentmemory
session_id: local-4fc0a22c307bd4ef14c6b4d0d8fe263b183b310fb4b05956a1b341bd7cac57e5
importance: 4
confidence: 1
---
# Summary

The agent read a Kilo command definition that classifies user prompts using an on-device FM router and suggests which MCP servers to enable, including an interactive accept/modify flow that toggles servers via /mcps.

## Facts
- Command: /classify $ARGUMENTS; defaults to last user message if no arguments
- Classifier binary: ~/.kilo/bin/fm_router, invoked with JSON containing prompt and labels
- Labels: redmine, git, desktop-commander, brave-search, basic-memory, context7, sequential-thinking, apple
- Label-to-server mapping: desktop-commander→desktop-commander, macos-community; basic-memory→basic-memory, docmost; apple→apple-mcp, iMCP; none→no servers
- Confidence threshold: 0.8; below it suggests enabling all servers
- Interactive flow: yes disables all except mapped servers via /mcps; no keeps all enabled; modify asks to toggle specific servers

## Concepts
- MCP server suggestion
- on-device FM classifier
- /classify command
- ~/.kilo/bin/fm_router

## Files
- `~/.config/kilo/command/classify.md`

_Importance: 4 · Confidence: 1_
