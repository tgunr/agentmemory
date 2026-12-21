---
type: CommandRun
title: Searched reminders-kanban plugin for multi-Mac and pickup logic
description: Searched Python files in /home/davec/.hermes/plugins/reminders-kanban for remote/host/machine/pickup/ssh/runtime references
resource: agentmemory://observation/obs_mxu4afol_8f988e588049
tags: ["multi-Mac support", "pickup lists configuration", "runtime.json management", "RPC method registration", "reminders-kanban plugin", "commandrun"]
timestamp: 2026-12-19T07:50:17.829606+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

A terminal command searched the reminders-kanban plugin source for keywords related to remote hosts, machines, pickup settings, and SSH. The results revealed multi-Mac support via claims.py (_host_name, "another Mac"), pickup_lists configuration in agent_settings.py, and runtime.json management in runtime.py. This establishes the plugin's cross-Mac task pickup architecture.

## Facts
- Plugin located at /home/davec/.hermes/plugins/reminders-kanban
- agent_settings.py defines DEFAULTS with pickup_lists, model, and reasoning keys
- claims.py contains _host_name(host) function and references to "another Mac" for foreign claims
- runtime.py handles runtime.json file creation and registers pickup.* RPC methods
- Files found: agent_settings.py, api, chat_preview, claims.py, execution, __init__.py, links, process_env.py, reminders, runtime.py, store, workflow
- Command exit code was 0 with no error

## Concepts
- multi-Mac support
- pickup lists configuration
- runtime.json management
- RPC method registration
- reminders-kanban plugin

## Files
- `/home/davec/.hermes/plugins/reminders-kanban/reminders_kanban/agent_settings.py`
- `/home/davec/.hermes/plugins/reminders-kanban/reminders_kanban/claims.py`
- `/home/davec/.hermes/plugins/reminders-kanban/reminders_kanban/runtime.py`
- `/home/davec/.hermes/plugins/reminders-kanban/reminders_kanban/__init__.py`

_Importance: 5 · Confidence: 1_
