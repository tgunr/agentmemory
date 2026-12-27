---
type: Search
title: Server-related functions and CLI args in imgtagplus/cli.py
description: Grepped for start_server, server host/port references
resource: agentmemory://observation/obs_mwzaioc3_5392aa8aeabd
tags: ["server daemon lifecycle", "CLI argument parsing", "search"]
timestamp: 2026-11-27T18:03:48.531571+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 4
confidence: 1
---
# Summary

Grep of imgtagplus/cli.py identified the daemon lifecycle functions and CLI entry points for starting/restarting the Web UI server. No _server_host or _server_port identifiers were matched, suggesting host/port config may be defined elsewhere or under different names.

## Facts
- Functions found: _get_server_pid, _is_imgtagplus_server_process, _wait_for_server_ready, start_server_daemon, stop_server_daemon, restart_server_daemon
- CLI flags: --start-server (line 259), --restart-server (line 402)
- Dispatch logic at lines 396-403: args.start_server calls start_server_daemon; args.restart_server calls restart_server_daemon
- Help text references "$ imgtagplus --start-server"

## Concepts
- server daemon lifecycle
- CLI argument parsing

## Files
- `imgtagplus/cli.py`

_Importance: 4 · Confidence: 1_
