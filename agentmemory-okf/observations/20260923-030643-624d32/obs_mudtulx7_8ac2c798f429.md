---
type: CommandRun
title: Browser Use API key probe returns HTTP 401
description: GET /api/v2/browsers rejected: missing X-Browser-Use-API-Key header
resource: agentmemory://observation/obs_mudtulx7_8ac2c798f429
tags: ["API authentication", "Browser Use API", "HTTP 401", "X-Browser-Use-API-Key header", "commandrun"]
timestamp: 2026-09-23T08:14:37.433104+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 4
confidence: 1
---
# Summary

A shell probe verified the Browser Use API key stored in .env, but the API returned 401 Unauthorized because the required X-Browser-Use-API-Key header was not sent. This indicates the Bearer Authorization alone is insufficient; the custom header must also be provided for browser-use cloud API v2.

## Facts
- Command extracted BROWSER_USE_API_KEY from /Users/davec/.hermes/.env; key length 46, prefix bu_L...
- curl GET request to https://api.browser-use.com/api/v2/browsers returned HTTP 401
- Error detail states Missing X-Browser-Use-API-Key header and directs to cloud.browser-use.com/settings?tab=api-keys
- Response body saved to /tmp/bu_probe.json

## Concepts
- API authentication
- Browser Use API
- HTTP 401
- X-Browser-Use-API-Key header

## Files
- `/Users/davec/.hermes/.env`
- `/tmp/bu_probe.json`

_Importance: 4 · Confidence: 1_
