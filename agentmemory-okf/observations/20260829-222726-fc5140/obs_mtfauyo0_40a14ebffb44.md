---
type: CommandRun
title: Gateway crash log reveals BrokenPipeError on stdin EOF
description: Inspected /Users/davec/.hermes/logs/tui_gateway_crash.log for unhandled exceptions
resource: agentmemory://observation/obs_mtfauyo0_40a14ebffb44
tags: ["Python BrokenPipeError", "stdin EOF recovery", "tui_gateway entry point", "gateway crash log analysis", "commandrun"]
timestamp: 2026-08-30T04:18:51.261262+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the tui gateway crash log and found that the gateway crashed with a BrokenPipeError after stdin EOF. The sequence shows SIGHUP received, then gateway exit due to peer-closed stdin, with the broken pipe occurring when _log_exit tried to write the exit reason to stderr. This indicates the parent process closed its end of the pipe before the gateway could flush its exit message.

## Facts
- Command used tail/grep on /Users/davec/.hermes/logs/tui_gateway_crash.log to find recent exceptions
- BrokenPipeError [Errno 32] occurred at entry.py line 253 in _log_exit when printing gateway-exit reason to stderr
- Gateway exit reason was "stdin EOF (peer closed)" at 2026-08-29 05:56:27
- SIGHUP was received at 2026-08-29 05:56:23 before the gateway exit
- Stack trace passes through _stdin_recovery.py handle_spurious_eof (line 111) calling log_fn
- Relevant files: entry.py lines 131, 253, 487, 491, 516; _stdin_recovery.py line 111
- Threads observed: MainThread (blocked on sys.stdin.readline), Thread-2 (_loop sleeping), hermes-gateway-heartbeat
- Gateway child pid=22629 was spawned at 2026-08-29T10:56:24.459Z before exiting

## Concepts
- Python BrokenPipeError
- stdin EOF recovery
- tui_gateway entry point
- gateway crash log analysis

## Files
- `/Users/davec/.hermes/logs/tui_gateway_crash.log`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/entry.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/_stdin_recovery.py`

_Importance: 4 · Confidence: 1_
