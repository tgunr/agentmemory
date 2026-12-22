---
type: CommandRun
title: Inspected Hermes gateway restart module and ops router
description: Terminal command read restart.py and grepped ops.py for def/restart symbols
resource: agentmemory://observation/obs_mxyf7d2b_ff0d2e9ad4f2
tags: ["gateway restart constants", "supervisor detection", "exit code mapping (sysexits.h)", "launchd/systemd/s6 service supervision", "drain timeout configuration", "commandrun"]
timestamp: 2026-12-22T08:06:54.947117+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the first 80 lines of the Hermes gateway restart module and searched ops.py for function/restart definitions. The output reveals exit-code semantics for supervisor-controlled restarts across systemd, s6, and launchd, plus environment-variable-based supervisor detection and default drain/grace timeouts sourced from hermes_cli config. This matters because it documents how fatal configuration exits are parked versus how transient restarts are signaled to process supervisors.

## Facts
- Command: sed -n 1,80p /home/davec/.hermes/hermes-agent/gateway/restart.py; echo =====; grep -n "def \|restart" /home/davec/.hermes/hermes-agent/hermes_cli/web_routers/ops.py | head -40
- restart.py defines GATEWAY_FATAL_CONFIG_EXIT_CODE = 78 (imported from hermes_constants, fallback 78)
- restart.py defines GATEWAY_SERVICE_RESTART_EXIT_CODE = 75 (EX_TEMPFAIL, graceful drain/reload restart)
- s6 finish script maps exit 78 to 125 so the supervisor stops restarting on fatal config errors
- launchd cannot gate on specific status; map_fatal_config_exit_for_launchd() maps 78→0 as a deliberate stop, while 75 and other failures pass through
- EXTERNAL_GATEWAY_SUPERVISOR_ENV = "HERMES_GATEWAY_EXTERNAL_SUPERVISOR" survives wrappers like sudo env -i
- LAUNCHD_LABEL_ENV = "HERMES_LAUNCHD_LABEL" forwarded by stderr-timestamp launchd wrapper
- Defaults loaded from hermes_cli config: restart_drain_timeout, signal_interrupt_grace_timeout, restart_after_turn_timeout, cron_drain_timeout; DEFAULT_GATEWAY_POST_INTERRUPT_GRACE_TIMEOUT = 5.0

## Concepts
- gateway restart constants
- supervisor detection
- exit code mapping (sysexits.h)
- launchd/systemd/s6 service supervision
- drain timeout configuration

## Files
- `/home/davec/.hermes/hermes-agent/gateway/restart.py`
- `/home/davec/.hermes/hermes-agent/hermes_cli/web_routers/ops.py`

_Importance: 4 · Confidence: 1_
