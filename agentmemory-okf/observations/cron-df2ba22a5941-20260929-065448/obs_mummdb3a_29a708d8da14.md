---
type: FileRead
title: Read launchd-wrapper.sh
description: Inspect the launchd startup script for agentmemory
resource: agentmemory://observation/obs_mummdb3a_29a708d8da14
tags: ["bash wrapper", "race condition", "launchd", "environment variables", "iii-engine", "fileread"]
timestamp: 2026-09-29T11:55:08.516350+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260929_065448
importance: 5
confidence: 1
---
# Summary

The script is a bash wrapper designed to run the iii-engine via launchd. It ensures the engine runs in the foreground and sets up the necessary environment for the agentmemory development build, specifically avoiding race conditions during worker spawning.

## Facts
- The script bypasses dist/cli.mjs to avoid a double-worker race condition.
- It executes the iii-engine directly using the dev-repo config.
- Key environment variables: AGENTMEMORY_DATA_DIR, AGENTMEMORY_DROP_STALE_INDEX, and REDIS_URL.
- III_BIN is located at /Users/davec/.local/bin/iii.
- III_CONFIG is located at /Users/davec/MCP_Local/agentmemory/iii-config.yaml.

## Concepts
- bash wrapper
- race condition
- launchd
- environment variables
- iii-engine

## Files
- `/Users/davec/.agentmemory/launchd-wrapper.sh`

_Importance: 5 · Confidence: 1_
