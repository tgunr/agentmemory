---
type: Error
title: Terminal tool rejected invalid "notify" parameter type
description: SSH stop of Hermes services never executed due to parameter validation failure
resource: agentmemory://observation/obs_mu1j8x2p_162df7ac5d1f
tags: ["terminal tool parameter validation", "SSH remote command execution", "systemd user services", "XDG_RUNTIME_DIR", "hermes-gateway", "hermes-dashboard", "error"]
timestamp: 2026-09-14T17:44:35.181522+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 3
confidence: 1
---
# Summary

The agent attempted to stop the hermes-gateway and hermes-dashboard user systemd services on pve.local as user davec via SSH, but the call was rejected because notify was passed as the string "True" instead of a JSON boolean. The remote services remain running and the command must be retried with notify: true or omitted.

## Facts
- Command submitted: ssh pve.local 'sudo -u davec XDG_RUNTIME_DIR=/run/user/$(id -u davec) systemctl --user stop hermes-gateway hermes-dashboard'
- Params included background: true, timeout: 240, notify: "True" (string)
- Error message: notify must be true/false (boolean) or a list of strings for output pattern matching
- The command did not run; both hermes-gateway and hermes-dashboard were not stopped
- Notable command pattern: systemctl --user with XDG_RUNTIME_DIR set for user davec on host pve.local

## Concepts
- terminal tool parameter validation
- SSH remote command execution
- systemd user services
- XDG_RUNTIME_DIR
- hermes-gateway
- hermes-dashboard

_Importance: 3 · Confidence: 1_
