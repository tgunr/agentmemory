---
type: CommandRun
title: XTool community API parameter experimentation via curl
description: POST requests to /community/v2/web/allpage/search with different machine filter fields
resource: agentmemory://observation/obs_mxkvqr5r_969f188db630
tags: ["API parameter experimentation", "curl POST JSON", "XTool community API", "XTool 社区 API", "commandrun"]
timestamp: 2026-12-12T20:41:07.071168+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

Executed a shell loop sending three curl POST requests to the XTool community search API, varying the machine filter parameter name (machines, machineIds, machineCode). All three calls succeeded with code:0 and returned paginated post lists, indicating the endpoint accepts multiple machine identifier formats. This appears to be exploratory API testing to determine the correct request schema.

## Facts
- Ran from /tmp/atomm, duration 6829ms, exit code 0, status ok
- Target endpoint: https://xcs-api.xtool.com/community/v2/web/allpage/search
- Tested three body variants: machines:[96], machineIds:[96], machineCode:"ZY015"
- All responses returned code:0 with data.list containing post entries
- Sample creators observed: lapinoux30 and zhukovmz; machineCode ZY015 returned zhukovmz
- Output truncated to first 300 bytes per request via head -c 300

## Concepts
- API parameter experimentation
- curl POST JSON
- XTool community API
- XTool 社区 API

## Files
- `/tmp/atomm`

_Importance: 5 · Confidence: 1_
