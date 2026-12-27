---
type: CommandRun
title: Searched local Hermes notes and config for dashboard credentials
description: Only a webapp link referenced the dashboard URL; no credential values were exposed
resource: agentmemory://observation/obs_my1yotx1_300961f460fd
tags: ["Hermes dashboard", "credential search", "systemd service", "environment variables", "commandrun"]
timestamp: 2026-12-24T19:35:41.173621+00:00
source: agentmemory
session_id: local-00561ffb5ee29d64fc843c22f8911d4e99d349ad15ec96f11f0e5cfbc536eba8
importance: 4
confidence: 1
---
# Summary

Commands searched local notes, configuration, and process environment for Hermes dashboard password references. The only match was a webapp link pointing to the dashboard URL; no credential values were found in .env or the process environment, and the user dashboard service is currently inactive.

## Facts
- grep found /home/davec/.hermes/webapp-link-t_33aba450.txt referencing sign-in at https://hermes.polymicro.net/ with a dashboard account
- No HERMES_DASHBOARD, BASIC_AUTH, or WEBAPP entries were found in /home/davec/.hermes/.env
- No HERMES_DASHBOARD, HERMES_WEB, or HERMES_LOCAL entries were found in process 2976847 environ
- hermes-dashboard.service is inactive (dead) and disabled
- Relevant .hermes entries include docs, gpu_price_report.md, secrets, and SOUL.md

## Concepts
- Hermes dashboard
- credential search
- systemd service
- environment variables

## Files
- `/home/davec/.hermes/webapp-link-t_33aba450.txt`
- `/home/davec/.hermes/.env`
- `/home/davec/.config/systemd/user/hermes-dashboard.service`

_Importance: 4 · Confidence: 1_
