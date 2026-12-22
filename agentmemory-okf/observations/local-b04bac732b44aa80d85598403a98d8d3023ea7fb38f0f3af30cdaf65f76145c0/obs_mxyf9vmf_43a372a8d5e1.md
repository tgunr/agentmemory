---
type: CommandRun
title: Inspected hermes-gateway systemd service and lifecycle guard scan function
description: Terminal command catted systemd unit and grepped scan_gateway_lifecycle in lifecycle_guard.py
resource: agentmemory://observation/obs_mxyf9vmf_43a372a8d5e1
tags: ["systemd user service", "gateway lifecycle guard", "command safety scanning", "defense-in-depth", "commandrun"]
timestamp: 2026-12-22T08:08:52.311843+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 6
confidence: 1
---
# Summary

A terminal command displayed the hermes-gateway systemd user service unit and the first 100 lines around scan_gateway_lifecycle in lifecycle_guard.py. The service runs the Hermes gateway binary with supervised restart behavior and custom stop/reload hooks. The Python function implements a total, never-raising lifecycle command scanner that returns an unsafe verdict and optional refusal reason, falling back to a direct scan if the referenced-script walk fails, to prevent guard crashes from breaking terminal access.

## Facts
- systemd service file located at ~/.config/systemd/user/hermes-gateway.service
- Service ExecStart runs /home/davec/.hermes/hermes-agent/.hermes/bin/hermes gateway run with WorkingDirectory=/home/davec/.hermes
- Service Restart=always, RestartSec=5, RestartForceExitStatus=75, KillMode=mixed, KillSignal=SIGTERM, TimeoutStopSec=210
- scan_gateway_lifecycle defined at line 1677 in /home/davec/.hermes/hermes-agent/cron/lifecycle_guard.py
- Function signature: (command: str, *, cwd, read_remote_script, gateway_pid) -> tuple[bool, Optional[str]] returning (unsafe, refusal)
- Guard enforces contract #76762: a guarded path must never crash the guard; falls back to direct scan on exception
- Referenced issues #77780 and #78256 note guard crashes break every terminal command until gateway restarts

## Concepts
- systemd user service
- gateway lifecycle guard
- command safety scanning
- defense-in-depth

## Files
- `~/.config/systemd/user/hermes-gateway.service`
- `/home/davec/.hermes/hermes-agent/cron/lifecycle_guard.py`

_Importance: 6 · Confidence: 1_
