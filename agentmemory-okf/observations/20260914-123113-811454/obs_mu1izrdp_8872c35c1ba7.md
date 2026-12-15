---
type: CommandRun
title: Check hermes-gateway service status
description: Remote execution via SSH to pve.local
resource: agentmemory://observation/obs_mu1izrdp_8872c35c1ba7
tags: ["systemd user service", "python venv", "remote service monitoring", "commandrun"]
timestamp: 2026-09-14T17:37:27.892485+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 3
confidence: 1
---
# Summary

The user checked the status of the hermes-gateway user-level systemd service on a remote host. The service is running normally under the user 'davec' using a dedicated virtual environment.

## Facts
- Service 'hermes-gateway.service' is currently active (running)
- Service started at 2026-09-14 12:35:33 CDT
- Main PID is 840627
- Process is running via a python venv: /home/davec/.hermes/hermes-agent/venv/bin/python
- Command being executed: python -m hermes_cli.main gateway run

## Concepts
- systemd user service
- python venv
- remote service monitoring

## Files
- `/home/davec/.config/systemd/user/hermes-gateway.service`
- `/home/davec/.hermes/hermes-agent/venv/bin/python`

_Importance: 3 · Confidence: 1_
