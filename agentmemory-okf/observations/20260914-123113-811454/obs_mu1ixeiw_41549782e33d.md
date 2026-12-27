---
type: CommandRun
title: Started hermes-gateway systemd user service on pve.local
description: SSH to pve.local as davec; daemon-reload, start, and status check completed
resource: agentmemory://observation/obs_mu1ixeiw_41549782e33d
tags: ["systemd user service", "hermes-gateway", "SSH remote execution", "commandrun"]
timestamp: 2026-09-14T17:35:37.921142+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.local reloaded the user systemd daemon for user davec, started the hermes-gateway service, waited 4 seconds, and confirmed it is running. The service launches the Hermes Agent Gateway Python module under a virtual environment, indicating a messaging platform integration component is now operational on the remote host.

## Facts
- Service hermes-gateway.service is active (running) since 2026-09-14 12:35:33 CDT
- Main PID 840627 running /home/davec/.hermes/hermes-agent/venv/bin/python -m hermes_cli.main gateway run
- Service file loaded from /home/davec/.config/systemd/user/hermes-gateway.service (disabled; preset: enabled)
- Memory 73.2M, CPU 2.527s, 3 tasks, CGroup user-501.slice/user@501.service/app.slice/hermes-gateway.service
- Exit code 0, no error output
- Command was flagged and auto-approved (stop/restart hermes gateway via shell-spliced verb)

## Concepts
- systemd user service
- hermes-gateway
- SSH remote execution

## Files
- `/home/davec/.config/systemd/user/hermes-gateway.service`
- `/home/davec/.hermes/hermes-agent/venv/bin/python`

_Importance: 5 · Confidence: 1_
