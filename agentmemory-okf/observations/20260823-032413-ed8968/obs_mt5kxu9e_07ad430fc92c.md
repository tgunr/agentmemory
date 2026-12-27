---
type: file_write
title: Created chunk-size probe script
description: /tmp/probe-chunk.sh probes agentmemory export endpoint
resource: agentmemory://observation/obs_mt5kxu9e_07ad430fc92c
tags: ["shell script", "curl benchmarking", "agentmemory export endpoint", "maxSessions chunking", "file_write"]
timestamp: 2026-08-23T09:03:19.920683+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 4
confidence: 1
---
# Summary

A helper shell script was created to benchmark the local agentmemory export endpoint across increasing maxSessions chunk sizes. It authenticates using the locally configured AGENTMEMORY_SECRET and reports HTTP status and timing for each request.

## Facts
- Wrote /private/tmp/probe-chunk.sh (359 bytes)
- Script reads AGENTMEMORY_SECRET from ~/.agentmemory/.env
- Script curls http://127.0.0.1:3111/agentmemory/export for maxSessions=1, 50, and 200 at offset=0
- Output includes HTTP status code and total request time with a 90-second max timeout
- Write was verified; lint was skipped because no linter exists for .sh files

## Concepts
- shell script
- curl benchmarking
- agentmemory export endpoint
- maxSessions chunking

## Files
- `/private/tmp/probe-chunk.sh`

_Importance: 4 · Confidence: 1_
