---
type: CommandRun
title: Searched hermes-agent codebase for restart-related code
description: Grep found _restart_slash_worker and restart handling across gateway and hermes_cli modules
resource: agentmemory://observation/obs_mxyf3b2s_57345e42b1b5
tags: ["restart handling", "pause-for-update", "gateway restart worker", "hermes_cli update commands", "commandrun"]
timestamp: 2026-12-22T08:03:45.748699+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 5
confidence: 1
---
# Summary

A terminal grep command searched the hermes-agent codebase for restart handling patterns. It identified _restart_slash_worker in tui_gateway/server.py and discovered restart-related logic spread across both gateway/ and hermes_cli/ directories, indicating a distributed restart/update mechanism in the system.

## Facts
- Command: grep -rn "restart" /home/davec/.hermes/hermes-agent/tui_gateway/server.py | head -40 plus file search for pause-for-update|request_restart|restart_when_idle
- _restart_slash_worker(sid, session) defined at line 1245 of tui_gateway/server.py
- Line 677 of server.py mentions "missed the event (or restarted) restores the card"
- Restart-related code found in gateway/ modules: dependency_generation_exit, slash_commands, restart_when_idle, control_socket, run_adapters, run_active_work_verb, run_shutdown, restart_notice, run, run_notifications, run_bootstrap
- Restart-related code found in hermes_cli/: update_cmd_force_stop, gateway, gateway_windows_startup, update_cmd_drain_report, update_cmd_posix_pause, config_defaults, windows_package_update_gateways, gateway_runtime
- Command completed successfully with exit code 0, duration 18484ms

## Concepts
- restart handling
- pause-for-update
- gateway restart worker
- hermes_cli update commands

## Files
- `/home/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/home/davec/.hermes/hermes-agent/gateway/restart_when_idle.py`
- `/home/davec/.hermes/hermes-agent/gateway/restart_notice.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/gateway.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/update_cmd_force_stop.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/update_cmd_posix_pause.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/gateway_runtime.py`

_Importance: 5 · Confidence: 1_
