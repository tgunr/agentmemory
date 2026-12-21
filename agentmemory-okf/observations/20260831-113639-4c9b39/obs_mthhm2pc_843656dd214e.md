---
type: file_write
title: Agent memory health check script written
description: Bash script querying agentmemory API endpoints on localhost
resource: agentmemory://observation/obs_mthhm2pc_843656dd214e
tags: ["bash script", "health check", "agentmemory API", "bearer token authentication", "file_write"]
timestamp: 2026-08-31T17:03:26.252665+00:00
source: agentmemory
session_id: 20260831_113639_4c9b39
importance: 5
confidence: 1
---
# Summary

A bash health check script was written to /tmp/am_health_check.sh (resolved to /private/tmp/am_health_check.sh). It authenticates to the local agentmemory API using a bearer token from ~/.agentmemory/.env, then queries both the /health and /search endpoints. The file was verified as written successfully.

## Facts
- Wrote 413 bytes to /tmp/am_health_check.sh, resolved to /private/tmp/am_health_check.sh
- Script reads AGENTMEMORY_SECRET from ~/.agentmemory/.env
- Script calls http://127.0.0.1:3111/agentmemory/health with Bearer auth
- Script calls /agentmemory/search with query "maple plaques glue-up" and limit 2

## Concepts
- bash script
- health check
- agentmemory API
- bearer token authentication

## Files
- `/private/tmp/am_health_check.sh`

_Importance: 5 · Confidence: 1_
