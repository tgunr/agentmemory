---
type: discovery
title: Listed ~/.hermes directory and logs
description: Terminal ls command revealed Hermes app directory state and large log files
resource: agentmemory://observation/obs_muo0lqn1_3311d58194db
tags: ["directory listing", "log files", "~/.hermes", "application state reconnaissance", "discovery"]
timestamp: 2026-09-30T11:21:22.713759+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 4
confidence: 1
---
# Summary

A terminal command listed the ~/.hermes directory and its logs subdirectory. The output reveals a Hermes application installation with configuration files, a git repository, caches, and exceptionally large log files (hundreds of megabytes) dated today, suggesting active debugging or error-heavy operation.

## Facts
- Command: ls -la ~/.hermes/ | head -40; echo "---- desktop logs ----"; ls -lat ~/.hermes/logs/ | head -20
- ~/.hermes/ contains .env, config.yaml, .hermes_history, .git, assets, attachments, cache, bin, backups, checkpoints, bot_relay, auth.json
- agentmemory_observer_debug.log is 22MB dated Sep 30 06:21
- config.yaml is 29KB with config.yaml.bak (27KB) present
- ~/.hermes/logs/ contains webui.log (88MB), mcp-stderr.log (424MB), tui_gateway_crash.log (144MB), gateway.error.log (60MB)
- Log files dated Sep 30 2026 indicate active recent operation

## Concepts
- directory listing
- log files
- ~/.hermes
- application state reconnaissance

## Files
- `~/.hermes/`
- `~/.hermes/logs/`

_Importance: 4 · Confidence: 1_
