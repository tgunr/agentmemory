---
type: CommandRun
title: POST search request to XTool community API
description: Ran from /tmp/atomm, fetched laser templates from xcs-api.xtool.com
resource: agentmemory://observation/obs_mxkvlffx_788135b19dac
tags: ["XTool community API", "laser processing templates", "REST API search", "Автомобиль", "Модель из фанеры", "commandrun"]
timestamp: 2026-12-12T20:36:58.605792+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 3
confidence: 1
---
# Summary

Executed a terminal curl command to search the XTool community API for laser templates, returning a JSON list of published templates. The first result is a BMW M3 plywood model template with Russian-language tags, indicating the platform hosts multilingual user-generated laser processing content.

## Facts
- Tool: terminal; command: curl POST to https://xcs-api.xtool.com/community/v2/web/allpage/search
- Request body: {\"current\":1,\"pageSize\":3,\"type\":\"laser\",\"types\":[\"laser\"]}
- Headers: Content-Type: application/json, User-Agent: Mozilla/5.0
- Response status: ok, code 0, duration 2092ms
- First result: template \"BMW M3 Competition · G80\" (id 382172) by user zhukovmz
- Template tags include Russian: \"Автомобиль\", \"Модель из фанеры\"
- Scenarios listed: \"Laser processing\", \"Blade cut\"
- Output truncated by head -c 3000; second template by pamlicocreations partially visible

## Concepts
- XTool community API
- laser processing templates
- REST API search
- Автомобиль
- Модель из фанеры

## Files
- `/tmp/atomm`

_Importance: 3 · Confidence: 1_
