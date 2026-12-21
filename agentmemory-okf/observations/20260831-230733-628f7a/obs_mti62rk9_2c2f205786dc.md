---
type: file_write
title: Write probe script to inspect agentmemory search response
description: Diagnostic Python script at /tmp/am-verify-raw.py calls local agentmemory API
resource: agentmemory://observation/obs_mti62rk9_2c2f205786dc
tags: ["agentmemory API search", "Python urllib request", "Bearer token authentication", "response schema inspection", "file_write"]
timestamp: 2026-09-01T04:28:15.751026+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 3
confidence: 1
---
# Summary

A temporary diagnostic script was created to inspect the raw shape of the agentmemory search API response, likely to understand how stored memory items are returned. The script is not part of the project source and is intended as a one-off introspection probe.

## Facts
- Script path: /tmp/am-verify-raw.py (resolved /private/tmp/am-verify-raw.py), 651 bytes, lint status ok
- Reads AGENTMEMORY_SECRET from ~/.agentmemory/.env and uses it as a Bearer token in an Authorization header
- Sends a POST JSON request to http://127.0.0.1:3111/agentmemory/search with query "SwiftUI" and limit 3
- Prints sorted top-level keys of the response and the first 2500 characters of indented JSON (default=str) to understand response schema

## Concepts
- agentmemory API search
- Python urllib request
- Bearer token authentication
- response schema inspection

## Files
- `/tmp/am-verify-raw.py`

_Importance: 3 · Confidence: 1_
