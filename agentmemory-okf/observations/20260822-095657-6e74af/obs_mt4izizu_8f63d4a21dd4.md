---
type: CommandRun
title: Inspected local AgentMemory CLI script am.py
description: Checked existence, permissions, and first 40 lines of /Users/davec/.hermes/scripts/am.py
resource: agentmemory://observation/obs_mt4izizu_8f63d4a21dd4
tags: ["AgentMemory", "Python CLI", "launchd service", "localhost HTTP API", "environment variable secrets", "commandrun"]
timestamp: 2026-08-22T15:20:53.222254+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 2
confidence: 1
---
# Summary

The command confirmed that am.py is present and inspected its header to understand how the AgentMemory CLI works. This establishes the available slash commands, service URL, and secret-loading behavior for future interactions with local AgentMemory.

## Facts
- File /Users/davec/.hermes/scripts/am.py exists, is 9539 bytes, owned by davec with permissions -rw-r--r--@, and was modified Aug 11 20:21.
- am.py is a Python 3 standard-library-only CLI front-end to a local AgentMemory instance, designed so Hermes quick_commands can wire /am slash commands in the chat UI.
- Subcommands: /am search query with optional --limit N and --source kilo|hermes; /am status; /am remember text...; /am recall query as an alias for search; /am grep session-id to dump a past conversation by Kilo task UUID or Hermes session id.
- AgentMemory service runs at http://localhost:3111 via the com.github.agentmemory launchd service.
- The bearer secret is read from the LAST AGENTMEMORY_SECRET= line in ~/.agentmemory/.env; that file may contain a placeholder line first.

## Concepts
- AgentMemory
- Python CLI
- launchd service
- localhost HTTP API
- environment variable secrets

## Files
- `/Users/davec/.hermes/scripts/am.py`
- `/Users/davec/.agentmemory/.env`

_Importance: 2 · Confidence: 1_
