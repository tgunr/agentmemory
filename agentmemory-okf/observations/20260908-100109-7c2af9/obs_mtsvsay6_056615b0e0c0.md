---
type: Search
title: Search for agentmemory found log matches
description: Searched for pattern "agentmemory" in project root, limit 10
resource: agentmemory://observation/obs_mtsvsay6_056615b0e0c0
tags: ["agentmemory", "log search", "agentmemory-bridge", "search"]
timestamp: 2026-09-08T16:25:39.400737+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 3
confidence: 1
---
# Summary

A search_files call for the pattern "agentmemory" returned 10 matches, all located in ./private/tmp/agentmemory-bridge.log. The matches are repeated startSession response 200 log entries from 2026-09-05 containing agentmemory-context XML tags referencing the hermes-agent project path. This indicates the agentmemory bridge was actively logging session context during that period.

## Facts
- Search returned total_count: 10 matches
- All matches are in file ./private/tmp/agentmemory-bridge.log
- Matched lines include timestamps 2026-09-05T09:06:01, 09:29:38, 09:38:19
- Matches are startSession response 200 entries containing agentmemory-context project="/Users/davec/.hermes/hermes-agent"
- Line numbers matched: 199, 202, 224, 242, 567, 568, 577, 695, 697, 704

## Concepts
- agentmemory
- log search
- agentmemory-bridge

## Files
- `./private/tmp/agentmemory-bridge.log`

_Importance: 3 · Confidence: 1_
