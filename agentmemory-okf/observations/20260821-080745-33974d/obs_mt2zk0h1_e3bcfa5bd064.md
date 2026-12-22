---
type: CommandRun
title: Found commands.catalog RPC handler location
description: Searched hermes-agent codebase for commands.catalog method registration
resource: agentmemory://observation/obs_mt2zk0h1_e3bcfa5bd064
tags: ["RPC method registration", "Python decorator @method", "commands.catalog handler", "commandrun"]
timestamp: 2026-08-21T13:29:10.491836+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 5
confidence: 1
---
# Summary

A terminal grep search was executed to locate where the commands.catalog RPC method is defined in the hermes-agent codebase. The search found the handler decorated with @method("commands.catalog") in tui_gateway/methods_tools.py at line 255, while no related registration exists in hermes_cli/web_server.py. This identifies the exact source location for the commands.catalog RPC method implementation.

## Facts
- The commands.catalog handler is registered at /Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py line 255 with decorator @method("commands.catalog")
- No CommandsCatalog class or commands.catalog reference found in hermes_cli/web_server.py
- Search command exited with code 0 and returned one match

## Concepts
- RPC method registration
- Python decorator @method
- commands.catalog handler

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`

_Importance: 5 · Confidence: 1_
