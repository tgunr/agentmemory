---
type: FileRead
title: Read gateway/run.py signal handler and host lock logic
description: Lines 4730+ from /Users/davec/.hermes/hermes-agent/gateway/run.py
resource: agentmemory://observation/obs_mx8zivm5_f4ae1b666fad
tags: ["Python async signal handling", "file locking / host gateway role", "graceful drain-and-relaunch", "EX_TEMPFAIL exit code 75", "fileread"]
timestamp: 2026-12-04T12:53:43.949181+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 4
confidence: 1
---
# Summary

Read portion of gateway/run.py revealing three key functions: a non-blocking pid-exit poller, a SIGUSR1 signal handler that triggers drain-aware gateway restart (distinct from config reload), and _claim_host_gateway_role which atomically acquires the host gateway lock to prevent a second gateway race, exiting with code 75 on loss so supervisors retry and resolve via attach logic.

## Facts
- File: /Users/davec/.hermes/hermes-agent/gateway/run.py
- _wait_for_pid_exit polls os.kill(pid, 0) non-blockingly via asyncio.sleep to detect process exit
- _start_gateway_make_restart_signal_handler builds SIGUSR1 handler performing graceful drain-and-relaunch, explicitly not an in-process config reload
- _claim_host_gateway_role claims host-wide gateway lock atomically; losing the race exits EX_TEMPFAIL (75), not parking code 78
- --force skips the standalone attach decision check exactly as in the attach path
- Lock prevents two simultaneously launched gateways from both proceeding when no owner record exists yet

## Concepts
- Python async signal handling
- file locking / host gateway role
- graceful drain-and-relaunch
- EX_TEMPFAIL exit code 75

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`

_Importance: 4 · Confidence: 1_
