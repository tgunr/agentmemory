---
type: CommandRun
title: Inspect TUI gateway crash log for thread dump and exception counts
description: Read tail of ~/.hermes/logs/tui_gateway_crash.log via terminal grep
resource: agentmemory://observation/obs_muo0mnah_df532920e7a2
tags: ["crash log analysis", "thread dump", "BrokenPipeError", "TUI gateway", "commandrun"]
timestamp: 2026-09-30T11:22:05.030623+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

The command inspected the TUI gateway crash log and found a thread dump plus a summary of exception types. BrokenPipeError is the most common recorded exception, followed by import/name errors; the final lifecycle entry shows a newly spawned gateway child without an exit code or signal yet.

## Facts
- Crash log tail contains thread dumps for many threads, including tui-readiness, tui-rpc, mcp-stderr, asyncio-waitpid, tui-notif-poller, relay-scope-op, hermes-periodic-scheduler, cleanup, hermes-lsp-loop, and compress-ctx-timeout.
- Distinct exception counts: 21 BrokenPipeError, 5 ImportError, 3 NameError, 1 OSError, 1 ModuleNotFoundError, 1 FileNotFoundError, 1 AttributeError.
- Last lifecycle line reports spawned gateway child pid=99439, killed=false, exitCode=null, signal=null, python=/Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3, cwd=/Users/davec.

## Concepts
- crash log analysis
- thread dump
- BrokenPipeError
- TUI gateway

## Files
- `~/.hermes/logs/tui_gateway_crash.log`

_Importance: 5 · Confidence: 1_
