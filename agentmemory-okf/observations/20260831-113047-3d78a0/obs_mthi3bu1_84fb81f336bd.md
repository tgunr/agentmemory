---
type: CommandRun
title: Abacus AI API listChatSessions returned 403 for all tested query variants
description: Terminal curl tests against https://api.abacus.ai/api/v1/listChatSessions
resource: agentmemory://observation/obs_mthi3bu1_84fb81f336bd
tags: ["API authentication testing", "REST API endpoint exploration", "Abacus AI API", "commandrun"]
timestamp: 2026-08-31T17:16:51.236388+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

A terminal command used curl to probe the Abacus AI listChatSessions endpoint with three different query parameter combinations. Every request was rejected with a 403 GenericPermissionDeniedError due to an invalid API key, so no session data was retrieved and the correct query parameter shape remains unknown.

## Facts
- Endpoint tested: https://api.abacus.ai/api/v1/listChatSessions with header "apiKey: ***"
- Three variants tested: no params, ?projectId=1503feb448, ?chatLLMId=1503feb448
- All three requests returned HTTP 403 with body {"success": false, "error": "Invalid API Key", "errorType": "GenericPermissionDeniedError"}

## Concepts
- API authentication testing
- REST API endpoint exploration
- Abacus AI API

## Files
- `https://api.abacus.ai/api/v1/listChatSessions`

_Importance: 5 · Confidence: 1_
