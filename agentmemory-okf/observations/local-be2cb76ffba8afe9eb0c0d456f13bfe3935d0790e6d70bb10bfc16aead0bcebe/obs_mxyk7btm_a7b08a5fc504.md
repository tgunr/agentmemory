---
type: CommandRun
title: Inspect hermes-gateway user service status and unit definition
description: Terminal check of systemd user unit and running Hermes gateway process
resource: agentmemory://observation/obs_mxyk7btm_a7b08a5fc504
tags: ["systemd user services", "Hermes agent gateway", "update recovery and closure verification", "Python launcher", "commandrun"]
timestamp: 2026-12-22T10:26:51.418526+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 2
confidence: 1
---
# Summary

A diagnostic terminal command checked the identity, systemd user service state, and unit file for the Hermes Agent Gateway. The gateway is healthy and running, but the unit output was truncated mid-script, so the full unit contents and any update-recovery details remain unknown.

## Facts
- User is davec (uid 501) with groups including sudo, docker, kvm, and ollama.
- hermes-gateway.service is a user systemd unit at /home/davec/.config/systemd/user/hermes-gateway.service, enabled and active (running) since 2026-12-22 02:30:38 CST, about 1h 56min uptime.
- Main PID is 2976847 (hermes) under /user.slice/user-501.slice/user@501.service/app.slice/hermes-gateway.service with 507 tasks, 2.2G memory (peak 2.4G), and 53min 49s CPU.
- The service launches via /home/davec/.hermes/tools/python-3.14.9+20261021-linux-x64/bin/python3 -I with sys.path set to /home/davec/.hermes/hermes-agent.
- The unit contains a startup closure-repair/recovery routine referencing hermes-update-pull, hermes-update-recovery, hermes_cli/_early_recovery.py, hermes_cli/update_lock.py, and hermes_cli/update_custody.py; output was truncated after the routine began.

## Concepts
- systemd user services
- Hermes agent gateway
- update recovery and closure verification
- Python launcher

## Files
- `/home/davec/.config/systemd/user/hermes-gateway.service`
- `/home/davec/.hermes/hermes-agent`
- `/home/davec/.hermes/tools/python-3.14.9+20261021-linux-x64/bin/python3`

_Importance: 2 · Confidence: 1_
