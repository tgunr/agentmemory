---
type: Error
title: Dangerous systemctl restart command blocked in cron job
description: Cron task attempted to restart mcp-agentmemory.service without user approval
resource: agentmemory://observation/obs_mxzwrlyj_31bce489eb93
tags: ["systemd user service management", "cron job dangerous command blocking", "approvals.cron_mode config.yaml", "error"]
timestamp: 2026-12-23T09:06:19.243033+00:00
source: agentmemory
session_id: local-5a95dbc082e5762a7e4294812dc43506a3915af8f9a5c808ea9c6d3886841224
importance: 5
confidence: 1
---
# Summary

A cron job attempted to restart the mcp-agentmemory systemd user service and verify port 3111 was listening, but the terminal tool blocked the command as dangerous because cron jobs execute without a user present to grant approval. The system recommends enabling cron_mode: approve in config.yaml to permit such commands. This highlights a constraint on automated service management in unattended cron contexts.

## Facts
- Command: systemctl --user restart mcp-agentmemory.service; sleep 3; systemctl --user is-active mcp-agentmemory.service; ss -ltnp | grep 3111
- Blocked reason: dangerous command (stop/restart system service) in cron job without user present to approve
- Suggested fix: set approvals.cron_mode: approve in config.yaml to allow dangerous commands in cron jobs
- Task ID: cron:9dfd463ca7d0:3f9f7acc3ec64bed9aa7e7e6b73eeaa1
- Workdir: /home/davec
- Command checked port 3111 listener after restart attempt

## Concepts
- systemd user service management
- cron job dangerous command blocking
- approvals.cron_mode config.yaml

## Files
- `config.yaml`
- `/home/davec`

_Importance: 5 · Confidence: 1_
