---
type: CommandRun
title: Inspected Hermes system prompt and MCP server config
description: Queried state.db and config.yaml via terminal heredoc
resource: agentmemory://observation/obs_mxz3057y_b69fdef31bca
tags: ["SQLite", "YAML configuration", "MCP servers", "system prompt", "tool groups", "Hermes", "commandrun"]
timestamp: 2026-12-22T19:13:08.974896+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A terminal script inspected the Hermes state database and YAML config, revealing 36 registered tools across six groups and that three of six checked MCP servers are enabled. This documents the current tool and server configuration state for reference.

## Facts
- Latest system prompt contains 36 tools in the tools array
- Tool groups listed: agentmemory, desktop_ui, docmost, personal_assistant, reminders_kanban, whiteboard
- Search description begins: "Search 3179 additional tools that are loaded on demand."
- MCP server enabled states: agentmemory=True, cloudflare=True, docmost=True, redmine=False, zen=False, ollama-router=False
- Database path: ~/.hermes/state.db; config path: /home/davec/.hermes/config.yaml
- Command exited with code 0 and was auto-approved via saved 'always' approval

## Concepts
- SQLite
- YAML configuration
- MCP servers
- system prompt
- tool groups
- Hermes

## Files
- `~/.hermes/state.db`
- `/home/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
