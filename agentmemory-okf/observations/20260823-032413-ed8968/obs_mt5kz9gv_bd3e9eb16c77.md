---
type: file_write
title: Probe script written to test Agent Memory export endpoint
description: write_file created /tmp/probe-bare.sh (resolved /private/tmp/probe-bare.sh)
resource: agentmemory://observation/obs_mt5kz9gv_bd3e9eb16c77
tags: ["Agent Memory", "HTTP API testing", "curl", "bash script", "endpoint probing", "404 debugging", "file_write"]
timestamp: 2026-08-23T09:04:26.283352+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 4
confidence: 1
---
# Summary

A diagnostic bash probe script was written to /tmp/probe-bare.sh to investigate Agent Memory export endpoint behavior. It authenticates via AGENTMEMORY_SECRET from ~/.agentmemory/.env and compares responses from the bare /agentmemory/export endpoint against a query-parameter variant (/agentmemory/export?maxSessions=200) that reportedly returns 404, saving output for inspection.

## Facts
- Wrote a 644-byte bash script to /tmp/probe-bare.sh (resolved path /private/tmp/probe-bare.sh), verified
- Script reads AGENTMEMORY_SECRET from ~/.agentmemory/.env and uses it as a Bearer token
- Tests bare GET http://127.0.0.1:3111/agentmemory/export with curl, saving body to /tmp/okf-bare.json
- Tests query variant http://127.0.0.1:3111/agentmemory/export?maxSessions=200, noted as the path that 404s
- Linter status skipped (no linter for .sh files)

## Concepts
- Agent Memory
- HTTP API testing
- curl
- bash script
- endpoint probing
- 404 debugging

## Files
- `/tmp/probe-bare.sh`

_Importance: 4 · Confidence: 1_
