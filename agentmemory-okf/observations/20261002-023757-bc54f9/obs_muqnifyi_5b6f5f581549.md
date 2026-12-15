---
type: CommandRun
title: Inspect staged changes in config.yaml
description: Reviewing git diff for system configuration updates
resource: agentmemory://observation/obs_muqnifyi_5b6f5f581549
tags: ["agent configuration", "MCP (Model Context Protocol)", "kanban orchestration", "memory compression", "commandrun"]
timestamp: 2026-10-02T07:38:12.421798+00:00
source: agentmemory
session_id: 20261002_023757_bc54f9
importance: 6
confidence: 1
---
# Summary

The user inspected the staged changes in the hermes configuration. The changes involve tightening agent constraints (max turns), increasing compression sensitivity, optimizing kanban orchestration, and cleaning up unused or deprecated MCP server definitions.

## Facts
- Changed `agent.max_turns` from 150 to 60.
- Reduced `compression.threshold` from 1.5 to 0.5.
- Updated `kanban` settings: `failure_limit` set to 1, added `max_in_progress: 1`.
- Added `kanban` and `web-search-plus` to known toolsets.
- Removed several MCP servers: Homebrew, brave-search, cloudflare, context7, desktop-commander, and git.

## Concepts
- agent configuration
- MCP (Model Context Protocol)
- kanban orchestration
- memory compression

## Files
- `~/.hermes/config.yaml`

_Importance: 6 · Confidence: 1_
