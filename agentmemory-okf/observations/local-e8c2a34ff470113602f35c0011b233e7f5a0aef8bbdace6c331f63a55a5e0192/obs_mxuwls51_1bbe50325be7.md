---
type: CommandRun
title: Hermes API server port and API_SERVER_KEY inspection
description: Terminal command checked listeners and grep'd gateway code for port 8642 and API_SERVER_KEY
resource: agentmemory://observation/obs_mxuwls51_1bbe50325be7
tags: ["API_SERVER_KEY authentication", "Hermes gateway API server configuration", "API server startup guard", "commandrun"]
timestamp: 2026-12-19T21:02:56.437805+00:00
source: agentmemory
session_id: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
importance: 5
confidence: 1
---
# Summary

An investigation command checked for Hermes/Python listeners and searched the gateway source for references to port 8642 and API_SERVER_KEY. It confirmed Hermes is running on port 9120, while the API server defaults to port 8642 and mandates a strong API_SERVER_KEY for startup and request authentication. This matters because it establishes how the local gateway authenticates and which ports/services are active.

## Facts
- Hermes process (pid 2874844) is listening on 127.0.0.1:9120
- DEFAULT_PORT = 8642 is defined in /home/davec/.hermes/hermes-agent/gateway/platforms/api_server.py:172
- API_SERVER_KEY is required for the API server to start; startup guard refuses to start if key is missing or too weak
- API key is resolved via get_secret("API_SERVER_KEY", "") at api_server.py:1367
- X-Hermes-Session-Key requests are rejected with 403 when not authenticated with API_SERVER_KEY (api_server.py:1632-1634)
- grep covered /home/davec/.hermes/hermes-agent/gateway and /home/davec/.hermes/hermes-agent/hermes_cli

## Concepts
- API_SERVER_KEY authentication
- Hermes gateway API server configuration
- API server startup guard

## Files
- `/home/davec/.hermes/hermes-agent/gateway/platforms/api_server.py`

_Importance: 5 · Confidence: 1_
