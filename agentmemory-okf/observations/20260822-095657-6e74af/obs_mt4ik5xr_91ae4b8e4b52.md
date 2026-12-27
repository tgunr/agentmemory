---
type: CommandRun
title: Read tui_gateway/slash_worker.py source
description: cat head -80 of the persistent slash-command worker in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mt4ik5xr_91ae4b8e4b52
tags: ["slash command worker", "TUI gateway", "import path hardening", "MCP discovery", "JSON lines protocol", "commandrun"]
timestamp: 2026-08-22T15:08:56.461091+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 4
confidence: 1
---
# Summary

Read the first 80 lines of slash_worker.py, revealing it is a long-lived child process that serves slash commands from a TUI session via a stdin/stdout JSON-lines protocol. It hardens sys.path against local package collisions before importing cli, and each worker independently runs bounded MCP discovery since the parent hermes serve process does not share its registry. Several issues (#51286, #51693, #61891) are referenced in comments explaining the design.

## Facts
- File read: ~/.hermes/hermes-agent/tui_gateway/slash_worker.py (first 80 lines)
- Worker is spawned as -m tui_gateway.slash_worker, one HermesCLI per TUI session
- Protocol: reads JSON lines {id, command} from stdin, writes {id, ok, output|error} to stdout
- Calls hermes_bootstrap.harden_import_path() before importing cli to prevent local utils/ package shadowing (issue #51286)
- Issue #51693 added the import-path guard to entry.py/acp_adapter/entry.py but missed this child worker
- Env knobs: HERMES_SLASH_WATCHDOG_POLL_S (default 2.0s), HERMES_SLASH_WATCHDOG_GRACE_S (default 5.0s)
- _prepare_slash_worker_runtime() starts bounded MCP discovery via hermes_cli.mcp_startup (issue #61891)
- Each slash_worker child is its own process; parent hermes serve discovery thread does not populate its registry
- _is_orphaned() detects when the worker no longer has its original POSIX parent

## Concepts
- slash command worker
- TUI gateway
- import path hardening
- MCP discovery
- JSON lines protocol

## Files
- `~/.hermes/hermes-agent/tui_gateway/slash_worker.py`

_Importance: 4 · Confidence: 1_
