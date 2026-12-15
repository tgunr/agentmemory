---
type: FileRead
title: Read launchd-wrapper.sh
description: Inspecting the agentmemory launch wrapper script
resource: agentmemory://observation/obs_mwunoqst_b45413282650
tags: ["LaunchAgent wrapper", "race condition mitigation", "environment variable configuration", "iii-engine", "fileread"]
timestamp: 2026-11-24T12:13:35.789259+00:00
source: agentmemory
session_id: local-7314a00c2988fba0da8f160ade6ae1d17b7c087db49135ca96000c6c1d0e9228
importance: 5
confidence: 1
---
# Summary

The user inspected the launchd wrapper script used to start the agentmemory service. The script reveals how the environment is configured and explains the architectural decision to bypass the CLI in favor of the iii-engine to prevent race conditions.

## Facts
- The script is a LaunchAgent wrapper for the agentmemory dev build.
- It runs the iii-engine directly to avoid a double-worker race condition caused by running dist/cli.mjs.
- AGENTMEMORY_DATA_DIR is set to /Users/davec/data/agentmemory
- REDIS_URL is set to redis://localhost:6379
- The engine is executed via iii-bin using iii-config.yaml

## Concepts
- LaunchAgent wrapper
- race condition mitigation
- environment variable configuration
- iii-engine

## Files
- `/Users/davec/.agentmemory/launchd-wrapper.sh`
- `/Users/davec/MCP_Local/agentmemory/iii-config.yaml`

_Importance: 5 · Confidence: 1_
