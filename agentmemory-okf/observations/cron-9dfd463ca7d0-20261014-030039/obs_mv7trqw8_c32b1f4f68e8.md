---
type: discovery
title: Search for port 3111 usage in agentmemory-hooks
description: Grep results for port 3111 across hook scripts
resource: agentmemory://observation/obs_mv7trqw8_c32b1f4f68e8
tags: ["REST API port", "health check endpoint", "process lifecycle management", "shell scripting", "discovery"]
timestamp: 2026-10-14T08:05:29.186088+00:00
source: agentmemory
session_id: cron_9dfd463ca7d0_20261014_030039
importance: 3
confidence: 1
---
# Summary

The user searched for references to port 3111 within the agentmemory-hooks directory. This revealed that port 3111 is the primary port for the agentmemory REST service and is used across several wrapper and stop scripts for health checks and process management.

## Facts
- Port 3111 is used for the agentmemory REST service.
- Default REST_URL is http://localhost:3111 unless AGENTMEMORY_URL is set.
- agentmemory-wrapper.sh contains logic to check connectivity via /agentmemory/livez.
- Scripts check if port 3111 is in LISTEN state using lsof.
- agentmemory-stop.sh manages ports 3111, 3112, and 49134.

## Concepts
- REST API port
- health check endpoint
- process lifecycle management
- shell scripting

## Files
- `/Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh`
- `/Volumes/AI/agentmemory-hooks/agentmemory-stop.sh`
- `/Volumes/AI/agentmemory-hooks/mirror-okf.sh`

_Importance: 3 · Confidence: 1_
