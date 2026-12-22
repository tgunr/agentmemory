---
type: file_edit
title: Document lifecycle guard bypasses and launchd plist anatomy
description: Patch to references/lifecycle-guard-details.md for the hermes-gateway-control reference
resource: agentmemory://observation/obs_mx8zsa5m_d78cd75e579e
tags: ["terminal lifecycle guard", "launchd plist KeepAlive semantics", "gateway supervision", "hermes gateway control", "file_edit"]
timestamp: 2026-12-04T13:01:02.698307+00:00
source: agentmemory
session_id: local-0c628ac5f26080359a45c7c82648bc5e2d00c05e60f65ea1fe0d54261b7c2c1d
importance: 7
confidence: 1
---
# Summary

Two patches to the hermes-gateway-control reference clarified how the terminal lifecycle guard actually behaves and how the gateway is launched under launchd. The details expand on branches A2/E and _targets_gateway_pid, and document the KeepAlive dict semantics (exit 0 parked, exit 75 respawned) that explain the SIGUSR1 drain → exit-75 relaunch path. This matters because it corrects the earlier assumption that KeepAlive was unconditional and that numeric-PID kills were universally blocked.

## Facts
- tools/terminal_tool_guards.py::gateway_lifecycle_block gates everything on _is_supervised_gateway_process() and passes gateway_pid=os.getpid() for the local backend; scan_gateway_lifecycle adds checks the regex lacks.
- Branch A2 blocks `hermes -p <profile> gateway restart|stop` only when the profile is the one running the guard; sibling-profile restarts stay allowed.
- Branch E (contains_host_interpreter_kill) blocks killers aimed at the interpreter image (pkill python, kill $(pidof python3)).
- _targets_gateway_pid blocks a kill whose LITERAL numeric PID equals the gateway's own, any signal including kill -USR1 <gateway_pid>; dynamic PIDs like $(pgrep …) are not resolved.
- Pattern scans command text AND any referenced/-c script on disk (recursive, depth 8).
- hermes gateway start is NOT blocked (only restart|stop); launchctl kickstart IS blocked when the label contains hermes-gateway/ai.hermes.gateway; launchctl submit/bootstrap are blocked label-independently (persistent KeepAlive jobs).
- NOT blocked: numeric-PID kill of any non-gateway process, launchctl getenv/unsetenv/list, hermes gateway list, pgrep, ps -E, lsof, and a raw os.kill() from execute_code (guard inspects command TEXT, never Python signal delivery).
- launchd plist ~/Library/LaunchAgents/ai.hermes.gateway.plist: Label ai.hermes.gateway; ProgramArguments runs /usr/bin/osascript -l JavaScript -e wrapping hermes --run-module hermes_cli.stderr_timestamp … hermes gateway run --external-supervisor with EnvironmentVariables.HERMES_SUPERVISED_CHILD=1.
- KeepAlive is a DICT { SuccessfulExit: false }, not <true/>: clean exit 0 is PARKED (no respawn), while non-zero exit (75 = GATEWAY_SERVICE_RESTART_EXIT_CODE) and crashes ARE respawned.
- ThrottleInterval is 30 (min respawn delay) and ExitTimeOut is 60 (graceful-drain headroom; gui domain clamps lower to 60).
- WorkingDirectory is /Users/davec/.hermes; EnvironmentVariables (PATH, HERMES_HOME, HERMES_SUPERVISED_CHILD) does NOT contain TERMINAL_CWD — the leak comes from the session launchd domain, not this plist.

## Concepts
- terminal lifecycle guard
- launchd plist KeepAlive semantics
- gateway supervision
- hermes gateway control

## Files
- `references/lifecycle-guard-details.md`
- `tools/terminal_tool_guards.py`

_Importance: 7 · Confidence: 1_
