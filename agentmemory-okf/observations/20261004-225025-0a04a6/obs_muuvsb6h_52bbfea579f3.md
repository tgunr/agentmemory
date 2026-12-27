---
type: discovery
title: Hermes WebUI skill: config, passwords, binding, troubleshooting
description: server.py on port 8787; password via env var or settings.json; bind defaults to 0.0.0.0
resource: agentmemory://observation/obs_muuvsb6h_52bbfea579f3
tags: ["Hermes WebUI", "password discovery", "PBKDF2 hashing", "env var priority", "network binding troubleshooting", "discovery"]
timestamp: 2026-10-05T06:40:54.422041+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

Loaded the hermes-webui skill documenting how to configure, manage, and troubleshoot the Hermes WebUI server. Covers password discovery and priority (env var over settings.json), manual hash generation, binding verification, and multi-interface network troubleshooting.

## Facts
- WebUI runs server.py from ~/hermes-webui/ typically on port 8787
- Desktop app sets HERMES_WEBUI_PASSWORD env var (not stored in settings.json, which shows password_hash null)
- Password priority: HERMES_WEBUI_PASSWORD env var > password_hash in ~/.hermes/webui/settings.json > none (auth disabled)
- Discover password from running server: PID=$(pgrep -f "hermes-webui/server.py"); ps -Ewww -p $PID | tr ' ' '\n' | grep HERMES_WEBUI_PASSWORD
- Changing password: WebUI Settings page recommended; manual PBKDF2 hash via .pbkdf2_key (600k iterations) for settings-based; or restart server with new env var
- Default bind: desktop app sets HERMES_WEBUI_HOST=0.0.0.0 (all interfaces)
- Verify listening: lsof -i :8787 -P | grep LISTEN; *:8787 = all interfaces, 127.0.0.1:8787 = localhost only
- Multi-interface troubleshooting: check all en* interfaces IPs; tcpdump on correct interface
- Skill version 1.4.0, author Hermes Agent, tags: hermes, webui, password, config, troubleshooting

## Concepts
- Hermes WebUI
- password discovery
- PBKDF2 hashing
- env var priority
- network binding troubleshooting

## Files
- `~/hermes-webui/server.py`
- `~/.hermes/webui/settings.json`

_Importance: 5 · Confidence: 1_
