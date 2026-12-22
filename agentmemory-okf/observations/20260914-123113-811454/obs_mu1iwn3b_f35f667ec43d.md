---
type: CommandRun
title: Retrieved Hermes gateway systemd user service config
description: SSH to pve.local read hermes-gateway.service unit file
resource: agentmemory://observation/obs_mu1iwn3b_f35f667ec43d
tags: ["systemd user service", "Python virtual environment", "Hermes agent gateway", "commandrun"]
timestamp: 2026-09-14T17:35:02.370608+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 5
confidence: 1
---
# Summary

Read the remote systemd user service file for the Hermes Agent Gateway via SSH. The service runs a Python module from a virtual environment, uses HERMES_HOME, restarts always on failure, and reloads with SIGUSR1. This defines how the messaging platform integration gateway is managed on pve.local.

## Facts
- Service: hermes-gateway.service (user systemd unit)
- ExecStart: /home/davec/ai/hermes-agent/venv/bin/python -m hermes_cli.main gateway run
- WorkingDirectory: /home/davec/.hermes
- Environment: HERMES_HOME=/home/davec/.hermes, VIRTUAL_ENV set, custom PATH including venv, node_modules/.bin, nvm v20.17.0
- Restart=always, RestartSec=5, RestartForceExitStatus=75, KillMode=mixed, KillSignal=SIGTERM
- ExecReload sends SIGUSR1 to $MAINPID; TimeoutStopSec=210; output goes to journal
- WantedBy=default.target; exit_code=0, no error

## Concepts
- systemd user service
- Python virtual environment
- Hermes agent gateway

## Files
- `/home/davec/.config/systemd/user/hermes-gateway.service`

_Importance: 5 · Confidence: 1_
