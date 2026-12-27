---
type: discovery
title: Machine filter accepts string code, not numeric id
description: xcs-api community search endpoint behavior for "machines" param
resource: agentmemory://observation/obs_mxkvtaho_29eb133249ab
tags: ["API filtering", "machine code", "xtool community search", "discovery"]
timestamp: 2026-12-12T20:43:05.436774+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 5
confidence: 1
---
# Summary

Tested the community search API with two machine filter formats. Using the string machine code "ZY015" correctly narrows to 1742 laser projects that support that machine. Using the numeric id 96 does not filter effectively (4307 results, including projects with no machines), so the API expects machine codes as strings.

## Facts
- Endpoint: POST https://xcs-api.xtool.com/community/v2/web/allpage/search
- Filtering with machines: ["ZY015"] (string machine code) returns 1742 laser projects, all supporting ZY015 (machine id 1)
- Filtering with machines: [96] (numeric id) returns 4307 projects including ones with empty machines arrays, indicating no effective filter
- Machine entries in results are (code, id) pairs, e.g. ZY015 has id 1
- Correct machine filter format is the string code, not the numeric database id

## Concepts
- API filtering
- machine code
- xtool community search

_Importance: 5 · Confidence: 1_
