---
type: CommandRun
title: Hermes services started on pve.local via systemd user
description: SSH command to start hermes-gateway and hermes-dashboard; gateway failed to exec, dashboard running on port 9119
resource: agentmemory://observation/obs_mu1iweqc_481092b10cb6
tags: ["systemd user services", "Hermes Agent Gateway", "Hermes Web Dashboard", "service activation failure (203/EXEC)", "SSH remote command execution", "commandrun"]
timestamp: 2026-09-14T17:34:51.536742+00:00
source: agentmemory
session_id: 20260914_123113_811454
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.local attempted to start two systemd user services for the Hermes platform. The dashboard service is active and serving on port 9119, but the gateway service is in a crash loop with status=203/EXEC, meaning the ExecStart binary could not be executed. This matters because the gateway integration component is not operational while the dashboard is.

## Facts
- SSH target: pve.local; user davec with XDG_RUNTIME_DIR set
- hermes-gateway.service: activating (auto-restart), Result: exit-code, ExecStart exited status=203/EXEC (PID 824048), loaded from /home/davec/.config/systemd/user/hermes-gateway.service (disabled)
- hermes-dashboard.service: active (running) since 2026-09-14 12:34:48 CDT, PID 824244, listening on 0.0.0.0:9119, Memory 50.0M, loaded from /home/davec/.config/systemd/user/hermes-dashboard.service (enabled)
- ExecStartPre for dashboard ran /home/davec/.hermes/hermes-agent/venv/bin/hermes dashboard --stop successfully
- Command was flagged (stop/restart hermes gateway via shell-spliced verb) and auto-approved by smart approval; exit_code 0

## Concepts
- systemd user services
- Hermes Agent Gateway
- Hermes Web Dashboard
- service activation failure (203/EXEC)
- SSH remote command execution

## Files
- `/home/davec/.config/systemd/user/hermes-gateway.service`
- `/home/davec/.config/systemd/user/hermes-dashboard.service`
- `/home/davec/ai/hermes-agent/venv/bin/python`
- `/home/davec/.hermes/hermes-agent/venv/bin/hermes`

_Importance: 5 · Confidence: 1_
