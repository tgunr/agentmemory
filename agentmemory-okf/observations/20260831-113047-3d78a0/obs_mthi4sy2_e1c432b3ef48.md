---
type: CommandRun
title: Abacus AI API test fails with 403 Invalid API Key
description: Terminal curl requests to listChatSessions, listDeployments, listLlmApps
resource: agentmemory://observation/obs_mthi4sy2_e1c432b3ef48
tags: ["API authentication", "REST API", "Abacus AI", "HTTP 403", "HTTP 404", "commandrun"]
timestamp: 2026-08-31T17:18:00.069050+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 4
confidence: 1
---
# Summary

A terminal command tested three Abacus AI API endpoints using curl with an API key. Authentication failed with 403 Invalid API Key for chat sessions and deployments, while listLlmApps returned a 404 indicating the action does not exist. This suggests invalid credentials and/or incorrect endpoint paths.

## Facts
- API key rejected with 403 GenericPermissionDeniedError for listChatSessions and listDeployments
- listLlmApps returned 404 Generic404Error: Action listLlmApps not found
- Base URL: https://api.abacus.ai/api/v1
- Project ID used: 1503feb448
- All curl commands exited with code 0 despite API errors

## Concepts
- API authentication
- REST API
- Abacus AI
- HTTP 403
- HTTP 404

_Importance: 4 · Confidence: 1_
