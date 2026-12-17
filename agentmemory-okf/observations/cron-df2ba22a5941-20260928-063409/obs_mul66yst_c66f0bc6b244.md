---
type: FileRead
title: Read launchd-wrapper.sh
description: Examining the agentmemory launch script
resource: agentmemory://observation/obs_mul66yst_c66f0bc6b244
tags: ["launchd wrapper", "race condition", "environment variables", "iii-engine", "process management", "fileread"]
timestamp: 2026-09-28T11:34:32.617928+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260928_063409
importance: 4
confidence: 1
---
# Summary

The user read the launchd wrapper script to understand how the agentmemory service is initialized. This explains the process for starting the engine and how it manages environment variables and potential race conditions between workers.

## Facts
- The script runs the iii-engine directly using iii-config.yaml to avoid a double-worker race condition.
- AGENTMEMORY_DATA_DIR is set to /Users/davec/data/agentmemory.
- REDIS_URL is configured to redis://localhost:6379.
- The script uses exec to keep the engine in the foreground for launchd management.
- It sets specific environment variables including AGENTMEMORY_DROP_STALE_INDEX="true".

## Concepts
- launchd wrapper
- race condition
- environment variables
- iii-engine
- process management

## Files
- `/Users/davec/.agentmemory/launchd-wrapper.sh`

_Importance: 4 · Confidence: 1_
