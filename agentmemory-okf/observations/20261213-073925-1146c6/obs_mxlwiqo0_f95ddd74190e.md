---
type: CommandRun
title: Probe /agentmemory/export: GET 413 oversized, POST 405
description: Testing export endpoint pagination and HTTP method support locally on port 3111
resource: agentmemory://observation/obs_mxlwiqo0_f95ddd74190e
tags: ["agentmemory export endpoint", "HTTP 413 payload too large", "HTTP 405 method not allowed", "pagination with maxSessions/offset", "collectionLimit/collectionOffset", "transport message size limit", "commandrun"]
timestamp: 2026-12-13T13:50:38.976933+00:00
source: agentmemory
session_id: 20261213_073925_1146c6
importance: 5
confidence: 1
---
# Summary

The agent tested the local agent memory export endpoint. A plain GET exceeds the ~60 MiB engine transport message limit and fails with 413, instructing the caller to paginate via maxSessions/offset or collectionLimit/collectionOffset or filter with collections. POST is not supported (405), so export retrieval must use GET with query-parameter pagination.

## Facts
- GET http://127.0.0.1:3111/agentmemory/export returned HTTP 413 with oversized=true
- Response payload reported bytes=62914659 (~60.0 MiB), limitBytes=62914560 (~60 MiB transport message limit), stoppedAt="observations", success=false
- Error message advises narrowing range with ?maxSessions / ?offset or paging with ?collectionLimit / ?collectionOffset, or requesting a subset with ?collections=
- POST /agentmemory/export with body {"maxSessions":1,"offset":0} returned HTTP 405 (Method Not Allowed)
- Auth used was an Authorization: Bearer token from an environment variable (redacted); responses saved to /tmp/exp_get.txt and /tmp/exp_post.txt

## Concepts
- agentmemory export endpoint
- HTTP 413 payload too large
- HTTP 405 method not allowed
- pagination with maxSessions/offset
- collectionLimit/collectionOffset
- transport message size limit

## Files
- `/tmp/exp_get.txt`
- `/tmp/exp_post.txt`

_Importance: 5 · Confidence: 1_
