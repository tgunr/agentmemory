---
type: CommandRun
title: Inspected Hermes logs for gateway/TUI crash diagnostics
description: Checked log sizes and tails during Hermes gateway/TUI crash investigation
resource: agentmemory://observation/obs_muo0m1m5_759b15f560ba
tags: ["Python thread dump", "asyncio event loop", "gateway process lifecycle", "Hermes log diagnostics", "log bloat", "commandrun"]
timestamp: 2026-09-30T11:21:36.937490+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 3
confidence: 1
---
# Summary

A terminal command inspected Hermes log sizes and tails while investigating TUI and gateway crashes. Logs are very large, especially mcp-stderr and tui_gateway_crash, and the crash log shows lingering thread dumps rather than a clear exception. Gateway diagnostics show an earlier pid 2878 run exited nonzero after asyncio.run returned false, but the full error is truncated.

## Facts
- Log sizes: mcp-stderr.log 411M; tui_gateway_crash.log 138M; gateway.error.log 58M; errors.log 2.0M; desktop.log 444K; agent.log 3.0M.
- tui_gateway_crash.log tail shows Python thread dumps: Thread-13 (_cleanup_thread_worker) sleeping in time.sleep(1), hermes-lsp-loop running an asyncio selector loop, and compress-ctx-timeout_0 blocked on a concurrent-futures work queue; no clear exception root cause is visible in the tail.
- The same log includes [tui-parent] 2026-09-30T11:20:20.460Z spawned gateway child pid=99439 killed=false exitCode=null signal=null python=/Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3 cwd=/Users/davec.
- gateway-exit-diag.log records gateway.start for pid=2878 with python 3.11.15 platform darwin argv /Users/davec/.hermes/hermes-agent/hermes_cli/main.py gateway run --external-supervisor and stdin_is_tty false; later entries show asyncio.run.returned success false and gateway.exit_nonzero for pid=2878, but the full exit error is truncated.

## Concepts
- Python thread dump
- asyncio event loop
- gateway process lifecycle
- Hermes log diagnostics
- log bloat

## Files
- `/Users/davec/.hermes/logs/mcp-stderr.log`
- `/Users/davec/.hermes/logs/tui_gateway_crash.log`
- `/Users/davec/.hermes/logs/gateway.error.log`
- `/Users/davec/.hermes/logs/errors.log`
- `/Users/davec/.hermes/logs/desktop.log`
- `/Users/davec/.hermes/logs/agent.log`
- `/Users/davec/.hermes/logs/gateway-exit-diag.log`

_Importance: 3 · Confidence: 1_
