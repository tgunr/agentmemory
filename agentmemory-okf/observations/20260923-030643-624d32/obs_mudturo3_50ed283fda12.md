---
type: CommandRun
title: Browser Use API browser listing probe
description: Queried /api/v2/browsers endpoint via terminal curl
resource: agentmemory://observation/obs_mudturo3_50ed283fda12
tags: ["Browser Use API", "API key authentication", "Browser provisioning status", "环境变量注入", "commandrun"]
timestamp: 2026-09-23T08:14:44.878596+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 5
confidence: 1
---
# Summary

A terminal command probed the Browser Use API v2 browsers endpoint using an API key sourced from a local .env file. The request returned HTTP 200 with an empty items list and zero total items, indicating no browsers are currently provisioned for the account. The output was written to /tmp/bu_probe2.json for later inspection.

## Facts
- Executed curl GET https://api.browser-use.com/api/v2/browsers with X-Browser-Use-API-Key header
- API key extracted from /Users/davec/.hermes/.env by grepping BROWSER_USE_API_KEY
- Response: HTTP 200 with body {"items":[],"totalItems":0,"pageNumber":1,"pageSize":10}
- No browsers are currently provisioned or available under the authenticated account
- Raw response saved to /tmp/bu_probe2.json

## Concepts
- Browser Use API
- API key authentication
- Browser provisioning status
- 环境变量注入

## Files
- `/Users/davec/.hermes/.env`
- `/tmp/bu_probe2.json`

_Importance: 5 · Confidence: 1_
