---
type: CommandRun
title: Export endpoint returns 413: response exceeds 60 MiB transport limit
description: Tested GET /agentmemory/export?maxSessions=1&offset=0 against local service on port 3111
resource: agentmemory://observation/obs_mxlwj77u_08ad258d3eff
tags: ["agentmemory export endpoint", "HTTP 413 payload too large", "transport message size limit", "API pagination (maxSessions, offset, collectionLimit, collectionOffset)", "collections subset filtering", "oversized response handling", "commandrun"]
timestamp: 2026-12-13T13:51:00.426291+00:00
source: agentmemory
session_id: 20261213_073925_1146c6
importance: 5
confidence: 1
---
# Summary

Pagination parameters maxSessions=1 and offset=0 were insufficient to keep the agentmemory export response under the ~60 MiB engine transport message limit; the server returned HTTP 413 at 62916453 bytes, stopping at the "insights" collection. The error payload confirms the remedy lies in ?collectionLimit / ?collectionOffset or ?collections= subset filtering. This establishes that session-level pagination alone does not bound export size.

## Facts
- Command: curl to http://127.0.0.1:3111/agentmemory/export?maxSessions=1&offset=0 with Authorization Bearer header (token redacted), --max-time 120, saved output to /tmp/exp_paged.txt
- HTTP status 413, response body 319 bytes, request duration 8152 ms, exit_code 0
- Error JSON: bytes=62916453, limitBytes=62914560 (~60 MiB), oversized=true, stoppedAt="insights", success=false
- Error message advises narrowing the range with ?maxSessions / ?offset, paging the rest with ?collectionLimit / ?collectionOffset, or requesting a subset with ?collections=
- Even with maxSessions=1 and offset=0 the export exceeded the limit, stopping at the "insights" collection
- Top-level response keys: bytes, error, limitBytes, oversized, stoppedAt, success
- Python shape check confirmed JSON parses cleanly and success is False

## Concepts
- agentmemory export endpoint
- HTTP 413 payload too large
- transport message size limit
- API pagination (maxSessions, offset, collectionLimit, collectionOffset)
- collections subset filtering
- oversized response handling

## Files
- `/tmp/exp_paged.txt`

_Importance: 5 · Confidence: 1_
