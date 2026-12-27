---
type: CommandRun
title: xcs-api community search returns code 10000 with empty results
description: Terminal curl POST to xTool community API from /tmp/atomm
resource: agentmemory://observation/obs_mxkvxmeo_8c73f3b94782
tags: ["REST API search", "curl JSON POST", "xTool community API", "commandrun"]
timestamp: 2026-12-12T20:46:27.504312+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 4
confidence: 1
---
# Summary

A terminal command searched the xTool community project API for print and laser projects on specific machines. Both queries returned code 10000 with no pagination total and empty lists, indicating no matching projects were found or the filter combination was not accepted. This was an exploratory read with no files modified.

## Facts
- Ran two curl POST requests to https://xcs-api.xtool.com/community/v2/web/allpage/search with JSON bodies: crafts print/machine DT002 and crafts laser/machine ZY015
- Both responses returned code 10000, total None, and empty result lists
- Command exit code 0, duration 3423 ms, no error_message in hook output

## Concepts
- REST API search
- curl JSON POST
- xTool community API

_Importance: 4 · Confidence: 1_
