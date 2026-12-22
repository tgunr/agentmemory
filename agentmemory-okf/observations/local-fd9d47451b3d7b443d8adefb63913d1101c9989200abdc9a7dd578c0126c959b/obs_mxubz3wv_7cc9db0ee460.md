---
type: CommandRun
title: Agent memory search and recall API test via curl
description: post_tool_call terminal hook against http://10.1.2.1:3111
resource: agentmemory://observation/obs_mxubz3wv_7cc9db0ee460
tags: ["agent memory", "HTTP API", "Bearer token authentication", "search and recall", "commandrun"]
timestamp: 2026-12-19T11:25:26.287015+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 5
confidence: 1
---
# Summary

The agent tested the agent memory service by issuing three search queries and one recall request over HTTP to 10.1.2.1:3111, authenticating with a Bearer token sourced from /home/davec/.agentmemory/.env. Searches succeeded (HTTP 200) while recall returned 404, indicating the search endpoint is functional but the recall path returned not found for the given query.

## Facts
- Ran curl three times against /agentmemory/search with query "kanban dispatcher profile", limit 2
- All three searches returned HTTP 200 with times 2.38s, 2.31s, 1.54s
- Recall request to /agentmemory/recall with query "x", limit 1 returned HTTP 404 in 0.001s
- Authentication used Bearer token AGENTMEMORY_SECRET from /home/davec/.agentmemory/.env
- Command exit code 0, total duration 6678ms, no error

## Concepts
- agent memory
- HTTP API
- Bearer token authentication
- search and recall

## Files
- `/home/davec/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
