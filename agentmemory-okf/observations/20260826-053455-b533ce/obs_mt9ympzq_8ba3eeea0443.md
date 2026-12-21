---
type: FileRead
title: Persistent slash-command worker for HermesCLI TUI sessions
description: Read slash_worker.py implementing JSON-line stdin/stdout protocol with watchdog
resource: agentmemory://observation/obs_mt9ympzq_8ba3eeea0443
tags: ["slash command worker", "JSON lines protocol", "import path hardening", "parent death watchdog", "MCP discovery", "issue #51286", "issue #61891", "fileread"]
timestamp: 2026-08-26T10:37:40.497694+00:00
source: agentmemory
session_id: 20260826_053455_b533ce
importance: 5
confidence: 1
---
# Summary

The observation reads slash_worker.py, which implements a persistent per-TUI-session HermesCLI worker communicating via JSON lines over stdin/stdout. It hardens import paths to avoid shadowing by user-local packages (issue #51286), starts per-child MCP discovery (issue #61891), and runs a parent-death watchdog that exits after an orphan grace period if the parent process dies.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/slash_worker.py
- Protocol: reads JSON lines from stdin {id, command}, writes {id, ok, output|error} to stdout
- Calls hermes_bootstrap.harden_import_path() before importing cli to prevent local package shadowing (issue #51286)
- Issue #51693 added path guard to entry.py/acp_adapter/entry.py but missed this child worker
- Starts background MCP discovery per worker child because parent hermes serve discovery thread does not populate this registry (issue #61891)
- Implements parent-death watchdog: polls os.getppid(), on orphan waits for in-flight commands then os._exit(0)
- Env knobs: HERMES_SLASH_WATCHDOG_POLL_S (default 2.0s, min 0.05), HERMES_SLASH_WATCHDOG_GRACE_S (default 5.0s)
- _run() strips commands, prefixes "/" if missing, captures Rich Console output via StringIO

## Concepts
- slash command worker
- JSON lines protocol
- import path hardening
- parent death watchdog
- MCP discovery
- issue #51286
- issue #61891

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/slash_worker.py`

_Importance: 5 · Confidence: 1_
