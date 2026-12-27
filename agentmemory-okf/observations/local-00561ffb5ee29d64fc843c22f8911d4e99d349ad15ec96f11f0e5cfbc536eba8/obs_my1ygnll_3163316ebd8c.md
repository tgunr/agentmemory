---
type: CommandRun
title: Inspect Hermes service units and env password lines
description: Checked dashboard/gateway systemd configuration and local Hermes profile layout
resource: agentmemory://observation/obs_my1ygnll_3163316ebd8c
tags: ["systemd services", "Hermes dashboard", "Hermes gateway", "environment variables", "commandrun"]
timestamp: 2026-12-24T19:29:19.737604+00:00
source: agentmemory
session_id: local-00561ffb5ee29d64fc843c22f8911d4e99d349ad15ec96f11f0e5cfbc536eba8
importance: 4
confidence: 1
---
# Summary

Inspected the Hermes installation's service definitions and selected environment/profile details. The dashboard and gateway units use different Hermes executables and home paths, while password values in .env remained masked.

## Facts
- /home/davec/.hermes/.env contains HERMES_LOCAL_PASSWORD at line 496 and HERMES_WEB_PASSWORD at line 503; displayed values were masked.
- hermes-dashboard.service runs /home/davec/.hermes/hermes-agent/venv/bin/hermes dashboard --host 0.0.0.0 --port 9119 with WorkingDirectory=/home/davec.
- hermes-gateway.service runs /home/davec/.hermes/hermes-agent/.hermes/bin/hermes gateway run with HERMES_HOME=/home/davec/.hermes.
- /home/davec/.hermes/profiles/default contains config files, backups, cron, hooks, memories, caches, and other profile data.

## Concepts
- systemd services
- Hermes dashboard
- Hermes gateway
- environment variables

## Files
- `/home/davec/.hermes/.env`
- `/home/davec/.config/systemd/user/hermes-dashboard.service`
- `/home/davec/.config/systemd/user/hermes-gateway.service`
- `/home/davec/.hermes/profiles/default`

_Importance: 4 · Confidence: 1_
