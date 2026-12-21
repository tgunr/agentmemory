---
type: CommandRun
title: Tested Abacus AI API auth with apiKey and Bearer headers
description: Both attempts to list projects returned HTTP 403 Invalid API Key.
resource: agentmemory://observation/obs_mthhh370_33e62abeaca7
tags: ["Abacus AI API", "API authentication", "HTTP 403", "Authorization Bearer header", "apiKey header", "commandrun"]
timestamp: 2026-08-31T16:59:33.608960+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 4
confidence: 1
---
# Summary

The terminal command tested two possible Abacus AI API authentication methods for listing projects. Both failed with 403 Invalid API Key, indicating the credential or header scheme was rejected.

## Facts
- Used curl against https://api.abacus.ai/api/v1/listProjects with an API key value.
- Sending the key in the apiKey header returned HTTP 403 with {"success": false, "error": "Invalid API Key", "errorType": "GenericPermissionDeniedError"}.
- Sending the same key as Authorization: Bearer also returned HTTP 403 with the same Invalid API Key and GenericPermissionDeniedError response.
- Responses were saved to /tmp/n1.json and /tmp/n2.json for inspection.

## Concepts
- Abacus AI API
- API authentication
- HTTP 403
- Authorization Bearer header
- apiKey header

## Files
- `/tmp/n1.json`
- `/tmp/n2.json`

_Importance: 4 · Confidence: 1_
