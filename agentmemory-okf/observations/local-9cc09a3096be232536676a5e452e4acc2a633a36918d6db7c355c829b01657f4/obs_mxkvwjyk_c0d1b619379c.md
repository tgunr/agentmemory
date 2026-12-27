---
type: CommandRun
title: Tested xTool community search API with three payload variants
description: POST requests to https://xcs-api.xtool.com/community/v2/web/allpage/search from /tmp/atomm
resource: agentmemory://observation/obs_mxkvwjyk_c0d1b619379c
tags: ["API testing", "HTTP POST", "curl", "JSON payload", "xTool community API", "xTool 社区 API", "commandrun"]
timestamp: 2026-12-12T20:45:37.676727+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 4
confidence: 1
---
# Summary

A terminal command iterated over three search request bodies against the xTool community API, extracting the response code and pagination total for each. All requests returned code 10000 with no pagination total, suggesting the endpoint may require different parameters or authentication to return usable results. This appears to be API exploration or debugging work.

## Facts
- Ran curl POST to xcs-api.xtool.com/community/v2/web/allpage/search with 3 JSON body variants
- Payload 1: laser type, types [laser], tags [121]
- Payload 2: laser type + machines [ZY015]
- Payload 3: print type + machines [DT002]
- All three responses returned code 10000 and total: None
- Command completed successfully with exit_code 0, duration 3967ms, no error

## Concepts
- API testing
- HTTP POST
- curl
- JSON payload
- xTool community API
- xTool 社区 API

## Files
- `/tmp/atomm`

_Importance: 4 · Confidence: 1_
