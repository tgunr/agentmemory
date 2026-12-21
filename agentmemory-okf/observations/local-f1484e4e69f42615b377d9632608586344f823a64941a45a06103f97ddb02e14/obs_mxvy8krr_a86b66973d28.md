---
type: CommandRun
title: Exported agent memory sessions via local API
description: POST tool call output from execute_code querying http://127.0.0.1:3111/agentmemory/export
resource: agentmemory://observation/obs_mxvy8krr_a86b66973d28
tags: ["agent memory export", "API pagination", "Bearer token authentication", "local API inspection", "commandrun"]
timestamp: 2026-12-20T14:36:25.767487+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

Executed Python code that retrieved an API secret from ~/.agentmemory/.env, called the local agent memory export endpoint with pagination parameters, saved the JSON to /tmp/pve_export_page.json, and inspected its structure. The API returned version 0.9.33 with 2 sessions, 1 observation, and pagination indicating 10722 total items remaining.

## Facts
- Read AGENTMEMORY_SECRET from ~/.agentmemory/.env and used it as Bearer token
- Called curl against http://127.0.0.1:3111/agentmemory/export?collections=sessions&maxSessions=2&offset=0
- Response saved to /tmp/pve_export_page.json; HTTP 200, 2993 bytes
- JSON top-level keys: collectionPagination, exportedAt, memories, observations, pagination, profiles, sessions, summaries, version
- Export contained 2 sessions and 1 observation; version 0.9.33
- Pagination: hasMore True, limit 2, offset 0, total 10722
- Command completed successfully in ~22.78 seconds with exit code 0

## Concepts
- agent memory export
- API pagination
- Bearer token authentication
- local API inspection

## Files
- `/tmp/pve_export_page.json`
- `~/.agentmemory/.env`

_Importance: 5 · Confidence: 1_
