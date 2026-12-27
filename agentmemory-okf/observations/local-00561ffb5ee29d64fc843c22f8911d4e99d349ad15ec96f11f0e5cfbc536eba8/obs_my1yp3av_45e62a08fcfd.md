---
type: CommandRun
title: Inspected webapp launcher and secrets directory
description: Ran diagnostic commands for webapp link, secrets, and launcher code
resource: agentmemory://observation/obs_my1yp3av_45e62a08fcfd
tags: ["Webapp launcher", "Gateway control socket", "One-use launch link", "commandrun"]
timestamp: 2026-12-24T19:35:53.335190+00:00
source: agentmemory
session_id: local-00561ffb5ee29d64fc843c22f8911d4e99d349ad15ec96f11f0e5cfbc536eba8
importance: 4
confidence: 1
---
# Summary

Diagnostic commands checked for a saved webapp link, listed the secrets directory, and read the beginning of the webapp launcher. The saved link file was absent, while the launcher source confirms it obtains one-use launch links from the gateway over the control socket.

## Facts
- The file /home/davec/.hermes/webapp-link_t_33aba450.txt does not exist.
- /home/davec/.hermes/secrets contains hermes-backup.pass, README.md, and voipms.env with restrictive permissions.
- hermes_cli/webapp_launcher.py documents the gateway-served Webapp and one-use launch link flow.
- The launcher builds the bundle, starts or uses the gateway, requests a one-use launch link over the control socket, and handles browser opening by platform.
- The attempted link inspection included redaction for ticket, token, password, and pw query parameters.

## Concepts
- Webapp launcher
- Gateway control socket
- One-use launch link

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/webapp_launcher.py`

_Importance: 4 · Confidence: 1_
