---
type: FileRead
title: Read launchd-wrapper.sh
description: Examining the service wrapper for the agentmemory development build
resource: agentmemory://observation/obs_mu847xuz_fade649312e9
tags: ["launchd wrapper", "race condition prevention", "environment configuration", "iii-engine", "fileread"]
timestamp: 2026-09-19T08:18:18.535320+00:00
source: agentmemory
session_id: cron_df2ba22a5941_20260919_031756
importance: 5
confidence: 1
---
# Summary

The file launchd-wrapper.sh is a shell script used to start the agentmemory dev build. It configures the environment and runs the iii-engine directly to prevent race conditions caused by redundant worker spawns.

## Facts
- The script bypasses dist/cli.mjs to avoid a double-worker race condition.
- It executes the iii-engine directly using iii-config.yaml.
- Environment variables set include AGENTMEMORY_DATA_DIR, AGENTMEMORY_DROP_STALE_INDEX, and REDIS_URL.
- The engine is executed via exec to ensure it remains in the foreground for launchd.

## Concepts
- launchd wrapper
- race condition prevention
- environment configuration
- iii-engine

## Files
- `/Users/davec/.agentmemory/launchd-wrapper.sh`

_Importance: 5 · Confidence: 1_
