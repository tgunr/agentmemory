---
type: Search
title: Hermes API server configured on port 8642 via config set
description: Session scroll around message 308725 showing protected config bypass and health verification
resource: agentmemory://observation/obs_mxyjtvk5_ebabc5a0c927
tags: ["hermes config set", "API server configuration", "health check", "session scroll", "search"]
timestamp: 2026-12-22T10:16:23.813641+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 6
confidence: 1
---
# Summary

A session_search scroll around message 308725 showed that direct file edits to the Hermes config were blocked for security, so the agent used hermes config set to enable the API server on 0.0.0.0:8642. The gateway applied the changes and restarted api_server; subsequent health and capabilities checks confirmed the server is running and responding with HTTP 200.

## Facts
- Session ID: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
- Direct edit of /home/davec/.hermes/config.yaml refused; must use hermes config set
- Set platforms.api_server.enabled=true, host=0.0.0.0, port=8642; gateway restarted api_server
- Health check on 127.0.0.1:8642 returned status ok, platform hermes-agent, version 1.0.8
- Capabilities endpoint returned HTTP 200

## Concepts
- hermes config set
- API server configuration
- health check
- session scroll

## Files
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.hermes/hermes-agent/.hermes/bin/hermes`

_Importance: 6 · Confidence: 1_
