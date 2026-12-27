---
type: FileRead
title: Read Hermes PopClip extension README (install + API server setup)
description: /home/davec/.hermes/kanban/attachments/t_025d5325/README.md lines 81-180
resource: agentmemory://observation/obs_mxyjywip_8b7d839cc569
tags: ["PopClip extension", "Hermes API server", "Idempotency-Key", "SSH tunnel", "API_SERVER_KEY", "fileread"]
timestamp: 2026-12-22T10:20:18.337819+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 4
confidence: 1
---
# Summary

Read continuation of the README covering build/send/report behavior, extension installation, and Hermes API server setup. Documents how to enable the API server, restart the gateway, verify health, and reach Hermes from another Mac via tunnel or LAN binding.

## Facts
- Extension build sends JSON body with Authorization: Bearer, fresh Idempotency-Key, and X-Hermes-Session-Key when conversation key set
- Requests go through PopClip's bundled axios using the mode's timeout
- Install via unzip + open Hermes.popclipext; extension lives in ~/Library/Application Support/PopClip/Extensions/
- Requires PopClip 2026.7/5992+ and macOS 13.5+
- API server off by default; enable with API_SERVER_ENABLED=true and strong API_SERVER_KEY in ~/.hermes/.env
- Restart gateway with `hermes gateway restart`; health check at http://127.0.0.1:8642/health (no auth)
- Server refuses to start with missing or weak key; key is full-access credential
- Defaults: API_SERVER_PORT=8642, API_SERVER_HOST=127.0.0.1 (loopback only)
- Remote access via SSH tunnel (ssh -N -L 8642:127.0.0.1:8642) or LAN by setting API_SERVER_HOST=0.0.0.0
- A 401 response opens extension settings; failures show short message in bar with shaking X

## Concepts
- PopClip extension
- Hermes API server
- Idempotency-Key
- SSH tunnel
- API_SERVER_KEY

## Files
- `/home/davec/.hermes/kanban/attachments/t_025d5325/README.md`

_Importance: 4 · Confidence: 1_
