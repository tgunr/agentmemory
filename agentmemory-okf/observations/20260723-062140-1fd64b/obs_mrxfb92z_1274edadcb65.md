---
type: CommandRun
title: jq slice fails on non-array JSON from sessions API
description: curl to localhost:3113/agentmemory/sessions returned object, not array
resource: agentmemory://observation/obs_mrxfb92z_1274edadcb65
tags: ["jq JSON filtering", "JSON object vs array", "HTTP GET API query", "commandrun"]
timestamp: 2026-07-23T11:23:56.217057+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 3
confidence: 1
---
# Summary

A terminal command queried the agent memory sessions API at localhost:3113 and attempted to slice the first two entries with jq. The request failed because the API returned a JSON object rather than an array, making the .[0:2] index operation invalid and producing exit code 5.

## Facts
- Command: curl -s "http://localhost:3113/agentmemory/sessions" | jq '.[0:2]'
- Error: jq: error (at <stdin>:0): Cannot index object with object
- Exit code: 5
- API response was a JSON object, so array slice notation .[0:2] is invalid

## Concepts
- jq JSON filtering
- JSON object vs array
- HTTP GET API query

_Importance: 3 · Confidence: 1_
