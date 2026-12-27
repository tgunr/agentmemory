---
type: FileRead
title: Kilo classify.md command definition inspected
description: ~/.config/kilo/command/classify.md
resource: agentmemory://observation/obs_mt2yzch4_908fe3cb4c67
tags: ["MCP server routing", "on-device classifier", "Kilo slash command", "fileread"]
timestamp: 2026-08-21T13:13:06.277310+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 3
confidence: 1
---
# Summary

The terminal command listed the Kilo command directory and printed classify.md, which defines a /classify slash command. It invokes a local fm_router binary to classify a user prompt against eight labels, maps the result to MCP server names, and interactively toggles servers based on user confirmation.

## Facts
- File exists at ~/.config/kilo/command/classify.md (1662 bytes)
- Command runs on-device FM classifier via ~/.kilo/bin/fm_router with prompt and label set
- Labels: redmine, git, desktop-commander, brave-search, basic-memory, context7, sequential-thinking, apple
- Maps classifier labels to Kilo MCP server names (e.g. desktop-commander -> desktop-commander, macos-community)
- Low confidence threshold is 0.8; suggests enabling all servers below that
- Acceptance flow offers yes/no/modify, then toggles MCP servers via /mcps

## Concepts
- MCP server routing
- on-device classifier
- Kilo slash command

## Files
- `~/.config/kilo/command/classify.md`

_Importance: 3 · Confidence: 1_
