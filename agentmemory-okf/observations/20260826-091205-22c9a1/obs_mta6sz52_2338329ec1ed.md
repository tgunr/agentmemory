---
type: CommandRun
title: Search for slash commands in gateway
description: Investigating /reset and model-switch commands in slash_commands.py
resource: agentmemory://observation/obs_mta6sz52_2338329ec1ed
tags: ["slash commands", "model switching", "session management", "commandrun"]
timestamp: 2026-08-26T14:26:29.220928+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

The user searched the gateway's slash command implementation to identify if /reset or model-switching commands are supported. The grep results confirm that both /reset and /model are explicitly handled by the gateway.

## Facts
- /reset is implemented via _handle_reset_command at line 144
- /model command is used to switch models, documented at line 1752
- /resume command is used to list or switch to previous sessions at line 4899
- The gateway handles /model, /reset, /usage, and /compress

## Concepts
- slash commands
- model switching
- session management

## Files
- `~/.hermes/hermes-agent/gateway/slash_commands.py`

_Importance: 5 · Confidence: 1_
