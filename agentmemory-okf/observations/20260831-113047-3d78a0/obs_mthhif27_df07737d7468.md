---
type: CommandRun
title: Tested API key auth variants for listProjects
description: Diagnostic curl sweep against api.abacus.ai /api/v1/listProjects
resource: agentmemory://observation/obs_mthhif27_df07737d7468
tags: ["API key authentication", "HTTP 403 Forbidden", "GenericPermissionDeniedError", "curl", "abacus.ai API", "commandrun"]
timestamp: 2026-08-31T17:00:35.643578+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

A curl variant sweep tested several API key header/query/body authentication formats against GET /api/v1/listProjects and one POST. Every attempt was rejected with HTTP 403, indicating the key was invalid or the accepted auth scheme was not among the variants tried.

## Facts
- GET /api/v1/listProjects with apikey header returned HTTP 403 and {"success": false, "error": "Invalid API Key", "errorType": "GenericPermissionDeniedError"}.
- GET with Api-Key header returned HTTP 403 and {"title": "403 Forbidden"}.
- GET with apiKey header and query parameter apiKey returned HTTP 403 with Invalid API Key / GenericPermissionDeniedError.
- POST /api/v1/listProjects with Content-Type application/json, apiKey header, and JSON body apiKey returned HTTP 403 with Invalid API Key / GenericPermissionDeniedError.
- Command exited with code 0.

## Concepts
- API key authentication
- HTTP 403 Forbidden
- GenericPermissionDeniedError
- curl
- abacus.ai API

_Importance: 5 · Confidence: 1_
