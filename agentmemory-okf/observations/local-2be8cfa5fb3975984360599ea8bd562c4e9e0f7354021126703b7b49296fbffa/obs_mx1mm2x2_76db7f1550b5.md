---
type: FileRead
title: Read launchd-wrapper.sh
description: Inspecting the LaunchAgent wrapper for agentmemory dev build
resource: agentmemory://observation/obs_mx1mm2x2_76db7f1550b5
tags: ["LaunchAgent wrapper", "race condition prevention", "shell script environment configuration", "iii-engine", "fileread"]
timestamp: 2026-11-29T09:17:55.142699+00:00
source: agentmemory
session_id: local-2be8cfa5fb3975984360599ea8bd562c4e9e0f7354021126703b7b49296fbffa
importance: 5
confidence: 1
---
# Summary

The user read the launchd-wrapper.sh script to understand how the agentmemory development environment is initialized. This script is critical for avoiding race conditions during worker spawning by bypassing the standard CLI entry point.

## Facts
- The script wraps the iii-engine to run with the dev-repo config.
- It prevents a double-worker race condition by running iii-engine directly instead of dist/cli.mjs.
- Environment variables include AGENTMEMORY_DATA_DIR, REDIS_URL, and PATH.
- Uses iii-bin located at /Users/davec/.local/bin/iii with config at /Users/davec/MCP_Local/agentmemory/iii-config.yaml.

## Concepts
- LaunchAgent wrapper
- race condition prevention
- shell script environment configuration
- iii-engine

## Files
- `/Users/davec/.agentmemory/launchd-wrapper.sh`

_Importance: 5 · Confidence: 1_
