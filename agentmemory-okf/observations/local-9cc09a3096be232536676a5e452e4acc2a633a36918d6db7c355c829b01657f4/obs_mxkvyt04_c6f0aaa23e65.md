---
type: discovery
title: Correct filter field names for XCS community search API
description: Tested cid/tagIds/categoryIds against allpage/search endpoint
resource: agentmemory://observation/obs_mxkvyt04_c6f0aaa23e65
tags: ["XCS API", "community search", "API parameter discovery", "discovery"]
timestamp: 2026-12-12T20:47:22.708293+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

Probed three candidate filter field names for category/tag 121 on the XCS community search API. The "cid" field caused a server-side Go unmarshal error, while both "tagIds" and "categoryIds" (arrays) returned identical 1742-result totals. Either array field is the correct way to filter by category/tag id.

## Facts
- Endpoint: POST https://xcs-api.xtool.com/community/v2/web/allpage/search
- Request body with "cid": 121 (number) fails with code 10000 "未知系统错误" and Go unmarshal error "number into Go struct field AllPageSearchV2Req.All" — cid is not the right field/type
- Request body with "tagIds": [121] succeeds (code 0), total 1742 results for type laser, machines ZY015
- Request body with "categoryIds": [121] also succeeds (code 0), total 1742 results — same as tagIds
- Other working params observed: current, pageSize, type, types, machines

## Concepts
- XCS API
- community search
- API parameter discovery

## Files
- `/tmp/atomm`

_Importance: 5 · Confidence: 1_
