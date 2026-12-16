---
type: CommandRun
title: Search for model switching logic in gateway
description: Investigating socket command types related to model selection
resource: agentmemory://observation/obs_mta6ryty_1fd45dba3703
tags: ["model switching", "slash commands", "session overrides", "event loop offloading", "commandrun"]
timestamp: 2026-08-26T14:25:42.164437+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

Executed a grep search across the gateway directory to identify how model switching commands are handled. The results show that model switching is implemented as a slash command that leverages the `hermes_cli` library and interacts with a session store for overrides.

## Facts
- The gateway uses slash commands to handle model switching via `hermes_cli.model_switch`.
- `slash_commands.py` contains logic for `_switch_model`, `parse_model_switch_args`, and `enrich_model_switch_warnings_for_gateway`.
- Model overrides are persisted using `async_session_store.set_model_override`.
- Model switching is offloaded from the event loop to prevent blocking.

## Concepts
- model switching
- slash commands
- session overrides
- event loop offloading

## Files
- `./gateway/slash_commands.py`

_Importance: 5 · Confidence: 1_
