---
type: FileRead
title: Read tui_gateway/slash_worker.py — persistent slash-command worker
description: One HermesCLI per TUI session; JSON-lines stdin/stdout protocol
resource: agentmemory://observation/obs_mt337s0s_d5c61433acb9
tags: ["slash worker", "import path hardening", "MCP discovery", "parent death watchdog", "HermesCLI", "fileread"]
timestamp: 2026-08-21T15:11:38.134166+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 5
confidence: 1
---
# Summary

Read the persistent slash-command worker used by the TUI gateway. It runs one HermesCLI per session, hardens import paths against CWD shadowing, prepares MCP discovery in the child process, and watches for parent death to self-terminate. Output was truncated mid-_run.

## Facts
- File: /Users/davec/.hermes/hermes-agent/tui_gateway/slash_worker.py
- Imports hermes_bootstrap and calls harden_import_path() before importing cli, to prevent a local utils/proxy/ui package from shadowing Hermes top-level modules (issue #51286)
- Env-overridable knobs: HERMES_SLASH_WATCHDOG_POLL_S (default 2.0, min 0.05) and HERMES_SLASH_WATCHDOG_GRACE_S (default 5.0, min 0.0)
- _prepare_slash_worker_runtime starts bounded background MCP discovery via hermes_cli.mcp_startup (issue #61891) because parent hermes serve discovery thread does not populate this child registry
- _start_parent_death_watchdog polls ppid; on orphaning, waits up to grace period while _in_flight set, then os._exit(0)
- _run normalizes command (strips, ensures leading /), captures stdout via io.StringIO and swaps Rich Console file handle

## Concepts
- slash worker
- import path hardening
- MCP discovery
- parent death watchdog
- HermesCLI

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/slash_worker.py`

_Importance: 5 · Confidence: 1_
