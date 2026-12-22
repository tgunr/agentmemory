---
type: CommandRun
title: Agent memory API query failed jq indexing
description: curl request to local agent memory observations endpoint piped to jq
resource: agentmemory://observation/obs_mrxfb9yw_342122cd2672
tags: ["agent memory API", "jq JSON parsing", "localhost:3113", "commandrun"]
timestamp: 2026-07-23T11:23:57.365854+00:00
source: agentmemory
session_id: 20260723_062140_1fd64b
importance: 2
confidence: 1
---
# Summary

An attempt was made to fetch agent memory observations for a specific session from a local API. The jq array slice failed because the response was an object rather than an array. This indicates the endpoint or expected response shape needs adjustment before parsing.

## Facts
- Command used curl against http://localhost:3113/agentmemory/observations with sessionId=20260722_161423_6e28d6
- Output piped to jq with filter '.[0:2]'
- jq failed with exit code 5 and error: Cannot index object with object
- The API response was a JSON object, not an array, so array slicing failed

## Concepts
- agent memory API
- jq JSON parsing
- localhost:3113

_Importance: 2 · Confidence: 1_
