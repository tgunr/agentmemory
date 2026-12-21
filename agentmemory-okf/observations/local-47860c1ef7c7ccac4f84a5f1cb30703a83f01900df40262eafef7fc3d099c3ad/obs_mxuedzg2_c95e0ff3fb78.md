---
type: CommandRun
title: Grep for API server config references in api_server.py
description: Searched gateway/platforms/api_server.py for API_SERVER_* environment variable usage
resource: agentmemory://observation/obs_mxuedzg2_c95e0ff3fb78
tags: ["API server configuration", "API_SERVER_KEY authentication", "environment variable configuration", "commandrun"]
timestamp: 2026-12-19T12:32:59.570242+00:00
source: agentmemory
session_id: local-47860c1ef7c7ccac4f84a5f1cb30703a83f01900df40262eafef7fc3d099c3ad
importance: 4
confidence: 1
---
# Summary

A terminal grep searched the API server implementation for references to API server configuration environment variables. Results show API_SERVER_KEY is a mandatory startup credential that is strength-validated and used to authenticate requests via the X-Hermes-Session-Key header, while host and port fall back to defaults. This confirms the API server's authentication and configuration requirements.

## Facts
- Command searched for API_SERVER_ENABLED, API_SERVER_KEY, API_SERVER_HOST, API_SERVER_PORT in gateway/platforms/api_server.py
- API_SERVER_KEY is required at startup, strength-validated, and used to authenticate via X-Hermes-Session-Key header (403 on rejection)
- API_SERVER_HOST defaults to DEFAULT_HOST; API_SERVER_PORT defaults to DEFAULT_PORT
- File path: /home/davec/.hermes/hermes-agent/gateway/platforms/api_server.py
- Command exit code 0, duration 118ms

## Concepts
- API server configuration
- API_SERVER_KEY authentication
- environment variable configuration

## Files
- `/home/davec/.hermes/hermes-agent/gateway/platforms/api_server.py`

_Importance: 4 · Confidence: 1_
