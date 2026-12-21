---
type: Search
title: SIGUSR1/SIGUSR2 usage in Hermes gateway/CLI code
description: Grep across hermes_cli and gateway dirs found SIGUSR1 drain-based restart pattern
resource: agentmemory://observation/obs_mx8zh1zw_c39c50c90ab3
tags: ["SIGUSR1 drain-based restart", "graceful shutdown", "POSIX signals", "asyncio event loop stall", "systemd service restart", "resume_pending handoff", "search"]
timestamp: 2026-12-04T12:52:18.908362+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 6
confidence: 1
---
# Summary

A grep was run to locate SIGUSR1/SIGUSR2 handling in the Hermes agent CLI and gateway source. Results show SIGUSR1 is the canonical drain-aware restart signal, with a SIGTERM/SIGKILL fallback when the event loop is stuck. This matters for understanding safe gateway restart and self-update behavior.

## Facts
- SIGUSR1 is used as a drain-aware restart signal: gateway refuses new turns, drains in-flight work, then exits; a fresh supervised PID starts instead of bare exit
- gateway.py:263-283 sends SIGUSR1 via os.kill after checking hasattr(signal, "SIGUSR1") and pid > 0 / process ancestry; Windows is acknowledged as a footgun since guarded by POSIX-only hasattr check
- gateway.py:275 maps SIGUSR1 in gateway/run.py to request_restart(via_service=True)
- gateway.py:311-324 notes an asyncio loop stalled (e.g. in-loop compression pass, issue #72707) cannot handle SIGTERM/SIGUSR1, so the drain wait burns until timeout
- gateway.py:3441 documents CLI wait for gateway exit after SIGUSR1 / self-restart (issue #77184)
- gateway.py:3645 falls back to bounded SIGTERM then SIGKILL when the event loop is provably dead, letting systemd relaunch
- gateway.py:3673-3680 returns the follow-up systemctl verb (start/...) after SIGUSR1 drain, avoiding loss of resume_pending handoff; SIGUSR1 is preferred over restarting because SIGTERM path can lose resume_pending
- update_cmd_posix_pause.py:18,445 and update_cmd_windows.py:906 reference the same SIGUSR1 request_restart drain as the post-update restart path
- gateway_supervised_restart.py lines 8,57,75,100 document that SIGUSR1 drain proves the old process left; a timeout prints a warning after wait_budget seconds
- update_cmd_maint.py:552 comments that graceful path failed when unit lacked SIGUSR1 wiring or drain exceeded budget

## Concepts
- SIGUSR1 drain-based restart
- graceful shutdown
- POSIX signals
- asyncio event loop stall
- systemd service restart
- resume_pending handoff

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/gateway.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/update_cmd_posix_pause.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/update_cmd_windows.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/gateway_supervised_restart.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/update_cmd_maint.py`

_Importance: 6 · Confidence: 1_
