---
type: CommandRun
title: Bluebubbles adapter connection decision logic investigated
description: Grep of /Users/davec/.hermes/hermes-agent/gateway/platforms/bluebubbles.py for connect/host/port/url/reconnect patterns
resource: agentmemory://observation/obs_mtbl28h3_072af3f34df8
tags: ["bluebubbles adapter", "platform connection logic", "HTTP API client configuration", "webhook host/port configuration", "server URL resolution", "commandrun"]
timestamp: 2026-08-27T13:53:22.019182+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 4
confidence: 1
---
# Summary

Investigated what decides connection in the bluebubbles platform adapter. The connect() method gates on server_url and password being present; server URL comes from config or BLUEBUBBLES_SERVER_URL env var, and webhook host/port come from extra config. The _api_url helper builds authenticated request URLs with a password query parameter.

## Facts
- Adapter file located at /Users/davec/.hermes/hermes-agent/gateway/platforms/bluebubbles.py
- connect() method defined at line 265, takes optional is_reconnect parameter, returns bool
- Connection requires self.server_url and self.password; if either missing, connect fails (line 266)
- Server URL resolved from extra config key "server_url" or env var BLUEBUBBLES_SERVER_URL (line 173-174)
- Webhook host and port read from extra config (lines 177-182)
- _api_url(path) constructs full request URL by appending path and password query parameter to server_url (lines 211-213)
- _private_api_enabled flag populated from server data during connect (line 280)

## Concepts
- bluebubbles adapter
- platform connection logic
- HTTP API client configuration
- webhook host/port configuration
- server URL resolution

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/platforms/bluebubbles.py`

_Importance: 4 · Confidence: 1_
