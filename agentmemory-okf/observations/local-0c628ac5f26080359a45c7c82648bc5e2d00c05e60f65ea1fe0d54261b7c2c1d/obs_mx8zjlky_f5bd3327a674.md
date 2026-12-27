---
type: FileRead
title: Read gateway shutdown/restart runner code
description: run_shutdown.py lines 1606+, offset read during post_tool_call hook
resource: agentmemory://observation/obs_mx8zjlky_f5bd3327a674
tags: ["gateway shutdown lifecycle", "systemd watchdog", "process registry kill_all", "restart when idle", "fileread"]
timestamp: 2026-12-04T12:54:17.602311+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 3
confidence: 1
---
# Summary

Observed a read of run_shutdown.py showing GatewayRunner shutdown-phase methods, including restart delegation, systemd watchdog start/stop, and tool subprocess termination during gateway shutdown. The code is best-effort teardown logic designed so one failing subsystem cannot block the rest of shutdown.

## Facts
- File read: /Users/davec/.hermes/hermes-agent/gateway/run_shutdown.py, offset 1606, limit 80
- request_restart() delegates to gateway.restart_when_idle.request_restart with detached and via_service params
- _start_systemd_watchdog() starts sd_notify via gateway.systemd_notify.SystemdWatchdog when running and configured
- _stop_kill_tool_subprocesses() kills tool subprocesses via process_registry.kill_all(source="gateway_shutdown") and marks cron jobs interrupted
- Kill step runs twice: after drain timeout and as final catch-all; references host shutdown orphan issues #41225/#46778

## Concepts
- gateway shutdown lifecycle
- systemd watchdog
- process registry kill_all
- restart when idle

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/run_shutdown.py`

_Importance: 3 · Confidence: 1_
