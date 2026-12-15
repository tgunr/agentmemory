---
type: FileRead
title: Read launchd-wrapper.sh
description: Inspecting the agentmemory dev build startup script
resource: agentmemory://observation/obs_mx3217mh_974aecd657d0
tags: ["LaunchAgent wrapper", "race condition prevention", "environment configuration", "iii-engine", "fileread"]
timestamp: 2026-11-30T09:17:21.497262+00:00
source: agentmemory
session_id: local-6afcb5d19971e4cf412f4dea87b83ebf385dd02ae064fbf0299e9388344ca9bf
importance: 4
confidence: 1
---
# Summary

The user read the launchd-wrapper.sh file to understand how the agentmemory development environment is bootstrapped. This script manages environment variables and prevents race conditions by bypassing the standard CLI entry point in favor of the engine-spawned worker.

## Facts
- The script acts as a LaunchAgent wrapper for the agentmemory dev build.
- It runs the iii-engine directly using a specific dev-repo config to avoid double-worker race conditions.
- Environment variables set include AGENTMEMORY_DATA_DIR, REDIS_URL, and PATH.
- The engine is executed via iii-bin with a specific iii-config.yaml.

## Concepts
- LaunchAgent wrapper
- race condition prevention
- environment configuration
- iii-engine

## Files
- `/Users/davec/.agentmemory/launchd-wrapper.sh`

_Importance: 4 · Confidence: 1_
