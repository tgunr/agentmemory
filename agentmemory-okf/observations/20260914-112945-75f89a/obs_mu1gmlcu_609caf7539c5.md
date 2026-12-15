---
type: CommandRun
title: Tail WebUI Logs
description: Reading the last 30 lines of the Hermes WebUI log file
resource: agentmemory://observation/obs_mu1gmlcu_609caf7539c5
tags: ["API monitoring", "health checks", "web server logs", "REST API", "commandrun"]
timestamp: 2026-09-14T16:31:14.310055+00:00
source: agentmemory
session_id: 20260914_112945_75f89a
importance: 2
confidence: 1
---
# Summary

The user executed a tail command to inspect the WebUI logs. The logs reveal healthy API traffic, including session management, profile retrieval, and routine health check endpoints.

## Facts
- Log file located at ~/.hermes/logs/webui.log
- Recent activity shows various API GET and POST requests (e.g., /api/session, /api/profiles, /api/workspaces, /api/session/new)
- Health checks (/health) are being performed periodically every 5 minutes from 127.0.0.1
- Status codes for the captured requests are consistently 200 (OK)

## Concepts
- API monitoring
- health checks
- web server logs
- REST API

## Files
- `~/.hermes/logs/webui.log`

_Importance: 2 · Confidence: 1_
