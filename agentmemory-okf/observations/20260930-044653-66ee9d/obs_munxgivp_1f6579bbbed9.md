---
type: Search
title: Grep for branch handling and local_command in CLI modules
description: Locating where the CLI input loop handles the "branch" subcommand
resource: agentmemory://observation/obs_munxgivp_1f6579bbbed9
tags: ["CLI command dispatch", "grep code search", "branch subcommand", "hermes_cli", "local_command handler", "search"]
timestamp: 2026-09-30T09:53:20.531226+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 3
confidence: 1
---
# Summary

The agent searched the Hermes CLI modules to locate where the "branch" command is matched in the input loop, suspecting cli_session_dock or cli_chat_turn_mixin. Neither file contained branch dispatch logic; the only hit was a comment in cli_tui_mixin.py about branch invalidation after reset. A secondary search for local_command handlers found only config_migrations.py, narrowing the search away from the initially assumed files.

## Facts
- Grep for "branch" across cli_tui_mixin.py, cli_session_dock.py, cli_chat_turn_mixin.py returned only one hit: cli_tui_mixin.py:1546 — "Every branch invalidates after reset: process_command() prints through patch_stdout" (a comment, not dispatch logic).
- cli_session_dock.py and cli_chat_turn_mixin.py produced no matches for "branch".
- Grep for "def.*handle_local_command|local_command" across hermes_cli/*.py matched only /Users/davec/.hermes/hermes-agent/hermes_cli/config_migrations.py.
- Search paths root: /Users/davec/.hermes/hermes-agent/hermes_cli/.
- Both commands exited 0; execute_code ran in reused session kernel (execution_count 38).

## Concepts
- CLI command dispatch
- grep code search
- branch subcommand
- hermes_cli
- local_command handler

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_tui_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_session_dock.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_chat_turn_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config_migrations.py`

_Importance: 3 · Confidence: 1_
