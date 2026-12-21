---
type: FileRead
title: Read stdio MCP parent-death watchdog supervisor
description: Inspected /Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py to understand orphaned MCP subprocess handling.
resource: agentmemory://observation/obs_mt2xp0im_29c4e11e9180
tags: ["stdio MCP", "parent-death watchdog", "process group termination", "POSIX process management", "orphaned subprocess cleanup", "Python stdlib supervisor", "fileread"]
timestamp: 2026-08-21T12:37:04.604108+00:00
source: agentmemory
session_id: 20260821_073525_f61b2b
importance: 6
confidence: 1
---
# Summary

The file defines a thin watchdog wrapper that lets stdio MCP servers be relaunched under a supervisor so orphaned processes are reaped when the parent Hermes process dies ungracefully. This matters because orphaned MCP clients can race for the same upstream SSE session and break new connections until the next opt-in orphan sweep runs.

## Facts
- The script is a standard-library-only parent-death watchdog supervisor for stdio MCP subprocesses, designed to avoid spawning the real MCP server directly as a Hermes child.
- It addresses macOS lacking Linux prctl(PR_SET_PDEATHSIG): if the Hermes process dies hard with kill -9, crash, or TUI/desktop force-quit, MCPServerTask.shutdown and _kill_orphaned_mcp_children do not run, leaving the MCP server and descendants such as mcp-remote's node process orphaned.
- Repeated ungraceful restarts can pile up orphaned processes competing for the same upstream SSE session, causing errors like "Invalid request parameters" and "Received request before initialization was complete" on a legitimate new connection.
- The supervisor spawns a background thread that polls the POSIX parent identity by comparing current getppid() against the parent PID recorded when the wrapper was created.
- When the original parent disappears, it terminates the real child's process group with SIGTERM, waits _TERM_GRACE_S, then SIGKILLs and exits.
- It runs the real command as its own child in a new session/process group via start_new_session, passes stdin/stdout/stderr through transparently as a no-op relay because MCP stdio uses those pipes directly, and does not act as a bytes-in-the-middle proxy.
- Constants are _POLL_INTERVAL_S = 2.0 and _TERM_GRACE_S = 3.0.
- Usage is python3 -m tools.mcp_stdio_watchdog --ppid <original_parent_pid> -- <real_command> <arg1> <arg2> ..., called from tools/mcp_tool.py::_run_stdio, which gates the POSIX-only wrap on os.name == "posix".
- If os.killpg is unavailable on non-POSIX systems, the fallback calls proc.terminate(), waits with a timeout, then proc.kill() on failure, avoiding AttributeError.

## Concepts
- stdio MCP
- parent-death watchdog
- process group termination
- POSIX process management
- orphaned subprocess cleanup
- Python stdlib supervisor

## Files
- `/Users/davec/.hermes/hermes-agent/tools/mcp_stdio_watchdog.py`

_Importance: 6 · Confidence: 1_
