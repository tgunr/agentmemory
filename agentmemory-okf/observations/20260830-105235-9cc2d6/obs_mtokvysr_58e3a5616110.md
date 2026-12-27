---
type: CommandRun
title: Restarted Hermes gateway launchd service via SSH
description: Remote kickstart of ai.hermes.gateway on davec@192.168.88.7
resource: agentmemory://observation/obs_mtokvysr_58e3a5616110
tags: ["launchd service management", "hermes gateway", "SSH remote execution", "servicio launchd hermes", "commandrun"]
timestamp: 2026-09-05T16:09:29.821799+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

A terminal command was run to restart the Hermes gateway launchd service using launchctl kickstart -k, which kills and restarts the service. The command was executed remotely via SSH to davec@192.168.88.7 inside the hermes-agent directory with appropriate environment variables. The operation was flagged as potentially disruptive (kills running agents) and auto-approved; it completed successfully with exit code 0.

## Facts
- Command: launchctl kickstart -k gui/$(id -u)/ai.hermes.gateway; sleep 3; pgrep -fl "gateway|tui_gateway" | head -5
- Executed over SSH to davec@192.168.88.7 with BatchMode and ControlPersist
- Remote working directory: /Users/davec/.hermes/hermes-agent
- Environment variables set: AI_AGENT=hermes-agent, HERMES_AGENT=true, GIT_PAGER=cat, PAGER=cat
- Command was flagged as "stop/restart hermes launchd service (kills running agents)" and auto-approved
- Exit code: 0

## Concepts
- launchd service management
- hermes gateway
- SSH remote execution
- servicio launchd hermes

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 5 · Confidence: 1_
