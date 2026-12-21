---
type: CommandRun
title: Abacus AI API calls return 403 Invalid API Key
description: Terminal curl requests to api.abacus.ai all rejected with authentication error
resource: agentmemory://observation/obs_mthi5sip_a532e64fb06b
tags: ["API authentication", "HTTP 403 Forbidden", "Abacus AI API", "REST API", "API キー認証", "commandrun"]
timestamp: 2026-08-31T17:18:46.172433+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

Attempted to query multiple Abacus AI API endpoints via curl with an API key authorization header, but every request was rejected with HTTP 403 and an "Invalid API Key" error. This indicates the provided credentials are invalid, expired, or lack the necessary permissions to access these endpoints.

## Facts
- Base URL: https://api.abacus.ai/api/v1
- Endpoints called: /listProjectsDashboard (POST), /listModels, /listModules, /listVerticals
- All four requests returned HTTP 403 with error "Invalid API Key" and errorType "GenericPermissionDeniedError"
- API key header was present but masked/redacted in the command

## Concepts
- API authentication
- HTTP 403 Forbidden
- Abacus AI API
- REST API
- API キー認証

_Importance: 5 · Confidence: 1_
