---
type: CommandRun
title: Git diff and API session check with auth failure
description: Diagnostic commands in /Volumes/AI/agentmemory returned HTTP 401 and empty git stats
resource: agentmemory://observation/obs_mrtmcu3e_120e6d88fc39
tags: ["git diff", "API authentication", "HTTP 401", "JSON parsing", "curl", "sessions endpoint", "commandrun"]
timestamp: 2026-07-20T19:30:02.707428+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 4
confidence: 1
---
# Summary

A diagnostic terminal command inspected recent git history for src/viewer/index.html and attempted to fetch session data from a local API. The git portion found only one relevant merge commit (d861079), while the API request failed with HTTP 401 Unauthorized, causing the Python JSON parser to throw a KeyError when expecting a 'sessions' key in the error response.

## Facts
- Command executed in /Volumes/AI/agentmemory
- Git commits d861079, c675b1c, bc450d9 checked against src/viewer/index.html
- Only commit d861079 produced output (merge commit 137df7f 93ae9bc by Dave Carlton, dated Thu Jul 16 13:19:01 2026)
- Curl to http://localhost:3111/agentmemory/sessions returned HTTP 401 with 24 bytes
- Auth token $AGENTMEMORY_SECRET sourced from /Users/davec/.agentmemory/.env
- Python json.load failed with KeyError: 'sessions' on /tmp/s2.json
- Exit code 1

## Concepts
- git diff
- API authentication
- HTTP 401
- JSON parsing
- curl
- sessions endpoint

## Files
- `/Volumes/AI/agentmemory`
- `src/viewer/index.html`
- `/Users/davec/.agentmemory/.env`
- `/tmp/s2.json`

_Importance: 4 · Confidence: 1_
