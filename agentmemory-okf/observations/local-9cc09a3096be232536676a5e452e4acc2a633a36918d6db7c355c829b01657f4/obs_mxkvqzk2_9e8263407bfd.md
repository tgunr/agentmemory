---
type: CommandRun
title: Tested xtool API machine filtering with machines vs machineIds
description: Compared three POST request bodies against /community/v2/web/allpage/search
resource: agentmemory://observation/obs_mxkvqzk2_9e8263407bfd
tags: ["API request parameter testing", "xtool community search API", "machine filtering field name", "commandrun"]
timestamp: 2026-12-12T20:41:17.954179+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

Three curl POST calls were made to the xtool community search API to test machine filtering behavior. The machines:[96] parameter successfully filtered results to different items, while machineIds:[96] had no effect and returned the unfiltered list. This confirms the correct field name for machine filtering is "machines", not "machineIds".

## Facts
- Endpoint: https://xcs-api.xtool.com/community/v2/web/allpage/search
- Request 1 (type=laser only): returned BMW M3 Competition, Moonlit Harbor Lightbox, Boîte carrée à emboîter; machines array empty
- Request 2 (added machines:[96]): returned different results (Puzzle items), confirming machines parameter filters
- Request 3 (used machineIds:[96] instead): returned same unfiltered results as request 1, meaning machineIds is ignored
- Response data keys: list, pagination, stat; pagination.total is None
- Command ran from /tmp/atomm, duration 6430ms, exit code 0

## Concepts
- API request parameter testing
- xtool community search API
- machine filtering field name

## Files
- `/tmp/atomm`

_Importance: 5 · Confidence: 1_
