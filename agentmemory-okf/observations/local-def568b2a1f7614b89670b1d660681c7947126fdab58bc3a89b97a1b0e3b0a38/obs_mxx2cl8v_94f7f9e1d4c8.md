---
type: CommandRun
title: Blocked systemctl restart command in unattended cron job
description: Cron job attempted to restart mcp-agentmemory.service without user approval
resource: agentmemory://observation/obs_mxx2cl8v_94f7f9e1d4c8
tags: ["cron job", "systemd service restart", "command approval blocking", "config.yaml", "commandrun"]
timestamp: 2026-12-21T09:19:17.647119+00:00
source: agentmemory
session_id: local-def568b2a1f7614b89670b1d660681c7947126fdab58bc3a89b97a1b0e3b0a38
importance: 4
confidence: 1
---
# Summary

A terminal command to restart the mcp-agentmemory.service systemd user service was blocked by the safety framework because cron jobs run unattended and cannot provide approval for dangerous service restarts. The block message instructs to set approvals.cron_mode: approve in config.yaml to permit dangerous commands in cron contexts.

## Facts
- Command: systemctl --user restart mcp-agentmemory.service && sleep 5 && systemctl --user is-active mcp-agentmemory.service
- Blocked reason: dangerous command (stop/restart system service) in cron job without user present to approve
- task_id: cron:9dfd463ca7d0:f7aa87c37d14493da97a31b2f1c71f6c
- tool_call_id: call-fc4fe6cd-de34-413b-a27e-728cf30ee0d3
- Exit code: -1, status: blocked, duration: 21ms
- Remediation: set approvals.cron_mode: approve in config.yaml to allow dangerous commands in cron jobs

## Concepts
- cron job
- systemd service restart
- command approval blocking
- config.yaml

## Files
- `config.yaml`

_Importance: 4 · Confidence: 1_
