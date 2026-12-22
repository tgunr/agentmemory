---
type: discovery
title: Inspected _is_supervised_gateway_process and systemd scope logic in gateway code
description: grep of /home/davec/.hermes/hermes-agent/gateway/systemd_scope.py revealed process identity and scope isolation patterns
resource: agentmemory://observation/obs_mxyfajp0_09c2aa3c2b70
tags: ["systemd scope isolation", "supervised gateway process identity", "Hermes gateway", "systemd-run --user --scope", "discovery"]
timestamp: 2026-12-22T08:09:23.508458+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 4
confidence: 1
---
# Summary

A terminal grep extracted the supervised gateway process identity check and related systemd scope construction code from systemd_scope.py. The code verifies the current process is the live Hermes gateway via environment marker, launch verification, and PID file ownership, and provides scope isolation for worker/cron children so OOMs or gateway restarts do not kill the wrong cgroup.

## Facts
- File inspected: /home/davec/.hermes/hermes-agent/gateway/systemd_scope.py
- _is_supervised_gateway_process() at line 234 returns True only if _HERMES_GATEWAY env var is "1", is_supervised_gateway_launch() is true, and get_running_pid(cleanup_stale=False) equals os.getpid()
- The function protects Windows Scheduled-Task gateways and self-kill guards (#113667)
- _build_systemd_scope_argv() wraps shell_argv in systemd-run --user --scope with memory accounting and --collect for self-cleaning transient scopes (#70716)
- RestartSafeScopeUnavailable exception is raised when a restart-safe scope cannot be obtained due to host-level issues (no user D-Bus / no systemd-run), never a child property (#114720)
- _warn_scope_degraded_once() warns once per consequence; _CRON_DEGRADED_CONSEQUENCE notes cron children run as direct subprocesses without cgroup isolation unless cron.require_restart_safe_scope=true

## Concepts
- systemd scope isolation
- supervised gateway process identity
- Hermes gateway
- systemd-run --user --scope

## Files
- `/home/davec/.hermes/hermes-agent/gateway/systemd_scope.py`

_Importance: 4 · Confidence: 1_
