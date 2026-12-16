---
type: FileRead
title: Read launchd-wrapper.sh
description: Inspection of the launchd service wrapper script
resource: agentmemory://observation/obs_mu9jmy62_168beba1919f
tags: ["bash wrapper script", "launchd configuration", "race condition avoidance", "environment variables", "iii-engine", "fileread"]
timestamp: 2026-09-20T08:17:39.190591+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260920_031706
importance: 4
confidence: 1
---
# Summary

The agent examined the launchd wrapper script to understand how the agentmemory service is initialized. This reveals the environment configuration, the use of redis, and the strategy used to prevent worker race conditions during startup.

## Facts
- The script runs the iii-engine directly using a dev-repo config.
- It avoids a double-worker race condition by bypassing dist/cli.mjs.
- Key environment variables: AGENTMEMORY_DATA_DIR, REDIS_URL, and AGENTMEMORY_DROP_STALE_INDEX.
- The engine is executed via iii-bin using a specific iii-config.yaml.

## Concepts
- bash wrapper script
- launchd configuration
- race condition avoidance
- environment variables
- iii-engine

## Files
- `/Users/davec/.agentmemory/launchd-wrapper.sh`

_Importance: 4 · Confidence: 1_
