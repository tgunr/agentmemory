---
type: CommandRun
title: Gateway process crash loop diagnostics
description: Tailed gateway-exit-diag.log and gateway.log to investigate recurring non-zero gateway exits
resource: agentmemory://observation/obs_mxm0bfxm_f450e6f73299
tags: ["gateway supervisor", "asyncio.run", "non-zero exit crash loop", "macOS", "Python 3.14.9", "state_db_integrity", "commandrun"]
timestamp: 2026-12-13T15:36:56.938877+00:00
source: agentmemory
session_id: 20261213_093525_713bd6
importance: 6
confidence: 1
---
# Summary

A terminal command inspected the tails of two Hermes gateway logs to diagnose a recurring crash loop. The logs show the gateway repeatedly starting via --external-supervisor and exiting non-zero after asyncio.run returns false, with an unclean prior exit noted for PID 5156. Root cause was not captured in the truncated tail output, so deeper log or code inspection is still needed.

## Facts
- Command ran tail -40 ~/.hermes/logs/gateway-exit-diag.log and tail -30 ~/.hermes/logs/gateway.log with exit status 0; output was truncated before the gateway.log content.
- Log shows repeated cycles where a gateway process starts with argv ["-c","gateway","run","--external-supervisor"], then asyncio.run returns success=false, followed by a gateway.exit_nonzero event.
- Observed PIDs include 2607, 5156, 11015, 15495, and 28329 (output truncated); each followed a gateway.start and later a non-zero exit.
- All runs report python 3.14.9 and platform darwin; detached=false, replace=false, stdin_is_tty=false.
- PID 5156 logged gateway.previous_unclean_exit with prior_pid 2607, prior_started_at 2026-12-05T09:52:14.406155+00:00, last_heartbeat_at 2026-12-05T05:04:00.234780+00:00, and state_db_integrity "deferred".

## Concepts
- gateway supervisor
- asyncio.run
- non-zero exit crash loop
- macOS
- Python 3.14.9
- state_db_integrity

## Files
- `~/.hermes/logs/gateway-exit-diag.log`
- `~/.hermes/logs/gateway.log`

_Importance: 6 · Confidence: 1_
