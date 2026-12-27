---
type: CommandRun
title: Abacus.AI API endpoint returns 404 HTML for all auth methods
description: Terminal curl tests against https://api.abacus.ai/v1/listProjects
resource: agentmemory://observation/obs_mthgyxy0_fcd42bd58d74
tags: ["API authentication testing", "Bearer token auth", "API key query param", "x-api-key header", "HTTP 404", "commandrun"]
timestamp: 2026-08-31T16:45:26.994864+00:00
source: agentmemory
session_id: 20260831_113047_3d78a0
importance: 5
confidence: 1
---
# Summary

Tested three common API authentication patterns against the Abacus.AI listProjects endpoint. Every request received a 404 status with the Abacus.AI marketing HTML page, indicating the API path is incorrect, deprecated, or requires a different base URL/route. No credentials were exposed in the logs.

## Facts
- Three authentication methods tested: Bearer token header, api_key query parameter, x-api-key header
- All three requests returned HTTP 404 with Abacus.AI landing page HTML instead of API JSON
- Target endpoint: https://api.abacus.ai/v1/listProjects
- curl exit code was 0; no transport-level errors occurred
- Response bodies saved to /tmp/ab1.json, /tmp/ab2.json, /tmp/ab3.json
- API key values were masked with *** in command input

## Concepts
- API authentication testing
- Bearer token auth
- API key query param
- x-api-key header
- HTTP 404

## Files
- `/tmp/ab1.json`
- `/tmp/ab2.json`
- `/tmp/ab3.json`

_Importance: 5 · Confidence: 1_
