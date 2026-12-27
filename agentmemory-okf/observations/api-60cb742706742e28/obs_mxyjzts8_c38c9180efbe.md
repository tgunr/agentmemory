---
type: CommandRun
title: Local Hermes API health and capabilities check
description: Checked .env, port 8642, health endpoint, and capabilities auth status
resource: agentmemory://observation/obs_mxyjzts8_c38c9180efbe
tags: ["Hermes Agent API", "local health check", "port 8642", "authentication 401", "commandrun"]
timestamp: 2026-12-22T10:21:01.448850+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 6
confidence: 1
---
# Summary

The agent ran a local diagnostic command to verify the Hermes API server configuration and availability. The server is listening on port 8642 and the health endpoint succeeds, but the capabilities endpoint returns 401 without authentication. This helps determine whether API access is configured and reachable.

## Facts
- The command inspected /home/davec/.hermes/.env and /home/davec/.hermes/config.yaml while redacting values after =.
- /home/davec/.hermes/.env exists with mode -rw-------, owner/group davec, size 26092 bytes, modified Dec 22 03:42.
- .env line 520 contains API_SERVER_KEY; its value was redacted in the output.
- Port 8642 is listening on 0.0.0.0 by process hermes with pid 2976847 and fd 205.
- GET http://127.0.0.1:8642/health returned {"status":"ok","platform":"hermes-agent","version":"1.0.8"}.
- GET http://127.0.0.1:8642/v1/capabilities returned HTTP 401, so an unauthenticated capabilities request was denied.

## Concepts
- Hermes Agent API
- local health check
- port 8642
- authentication 401

## Files
- `/home/davec/.hermes/.env`
- `/home/davec/.hermes/config.yaml`

_Importance: 6 · Confidence: 1_
