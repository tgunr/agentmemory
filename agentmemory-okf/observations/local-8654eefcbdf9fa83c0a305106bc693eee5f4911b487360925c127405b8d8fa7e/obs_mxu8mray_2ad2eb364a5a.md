---
type: CommandRun
title: Agentmemory sessions API returned empty response
description: Querying /agentmemory/sessions failed to return JSON
resource: agentmemory://observation/obs_mxu8mray_2ad2eb364a5a
tags: ["agentmemory API", "sessions endpoint", "JSON parse error", "commandrun"]
timestamp: 2026-12-19T09:51:51.226983+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 4
confidence: 1
---
# Summary

A diagnostic command checked the agentmemory data store and attempted to query the sessions API. The store contains 10752 state files and 10017 stream files, and the secret was successfully read, but the curl to the sessions endpoint returned an empty response, causing the JSON parse to fail. This suggests the API may be down, the endpoint path may be wrong, or authentication was rejected silently.

## Facts
- Dataset store has 10752 state files and 10017 stream files under /alpha/data/agentmemory/
- AGENTMEMORY_SECRET found in ~/.agentmemory/.env with length 64
- curl to http://127.0.0.1:3111/agentmemory/sessions returned empty/non-JSON body
- Python json.load failed with JSONDecodeError at line 1 column 1 (char 0)
- Exit code 1

## Concepts
- agentmemory API
- sessions endpoint
- JSON parse error

## Files
- `/alpha/data/agentmemory/state_store.db`
- `/alpha/data/agentmemory/stream_store`
- `~/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
