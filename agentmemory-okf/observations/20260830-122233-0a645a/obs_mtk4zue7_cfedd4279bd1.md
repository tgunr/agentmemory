---
type: CommandRun
title: Validate YAML config and restart hermes-dashboard on pve.local
description: SSH remote command execution on pve.local
resource: agentmemory://observation/obs_mtk4zue7_cfedd4279bd1
tags: ["SSH remote execution", "systemd user service restart", "YAML config validation", "Hermes agent/dashboard", "commandrun"]
timestamp: 2026-09-02T13:33:32.188333+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

An SSH command was executed on pve.local to validate the Hermes YAML configuration and restart the hermes-dashboard user service. The config parsed without errors, but the overall command exited with code 255 after the restart attempt, so the subsequent hermes status check never produced Model/Provider output. The service restart required explicit user approval, which was granted.

## Facts
- SSH target host: pve.local
- YAML config validated successfully at /home/davec/.hermes/config.yaml ("yaml ok")
- Attempted systemctl --user restart hermes-dashboard.service
- Command exited with code 255 after the restart step
- hermes status verification did not complete / no Model or Provider output
- Command required user approval for stopping/restarting a system service; approval was granted

## Concepts
- SSH remote execution
- systemd user service restart
- YAML config validation
- Hermes agent/dashboard

## Files
- `/home/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
