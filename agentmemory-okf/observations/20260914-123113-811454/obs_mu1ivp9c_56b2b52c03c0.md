---
type: CommandRun
title: Checked running services on pve.local via SSH
description: Ran sudo systemctl list-units filtered for hermes/dashboard/cron
resource: agentmemory://observation/obs_mu1ivp9c_56b2b52c03c0
tags: ["systemd service management", "SSH remote command execution", "服务状态检查", "commandrun"]
timestamp: 2026-09-14T17:34:18.520699+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 5
confidence: 1
---
# Summary

Executed a remote SSH command on pve.local to list running systemd services matching hermes, dashboard, or cron. Only cron.service was found active; hermes and dashboard services are not running. The command required sudo approval which was granted by the user.

## Facts
- SSH target host: pve.local
- Command: sudo systemctl list-units --type=service --state=running | grep -iE "hermes|dashboard|cron"
- Only cron.service is loaded active running (Regular background program processing daemon)
- No hermes or dashboard services are currently running
- Command required and received user approval due to sudo privilege flag
- Exit code: 0, no errors

## Concepts
- systemd service management
- SSH remote command execution
- 服务状态检查

## Files
- `pve.local`

_Importance: 5 · Confidence: 1_
