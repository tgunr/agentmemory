---
type: CommandRun
title: Stopped hermes-gateway and hermes-dashboard services via SSH
description: Ran as user davec on pve.local with systemd --user
resource: agentmemory://observation/obs_mu1j9k9w_78d6c4eac492
tags: ["systemd user services", "SSH remote command execution", "background process management", "commandrun"]
timestamp: 2026-09-14T17:45:05.222462+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 5
confidence: 1
---
# Summary

Stopped two user systemd services (hermes-gateway and hermes-dashboard) on remote host pve.local as user davec. The command ran successfully in the background but lacks notify_on_complete, so completion will not be reported automatically.

## Facts
- Command: ssh pve.local 'sudo -u davec XDG_RUNTIME_DIR=/run/user/$(id -u davec) systemctl --user stop hermes-gateway hermes-dashboard'
- Process started in background with session_id proc_99edf9fd0551 and pid 69750
- Exit code was 0 with no error reported
- Command was auto-approved after being flagged for stop/restart system service
- Hint warns background=true without notify_on_complete=true means silent execution with no completion notification

## Concepts
- systemd user services
- SSH remote command execution
- background process management

## Files
- `/run/user/$(id -u davec)`

_Importance: 5 · Confidence: 1_
