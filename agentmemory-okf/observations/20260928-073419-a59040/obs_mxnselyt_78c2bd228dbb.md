---
type: CommandRun
title: Search agent logs for runtime errors
description: Running grep on hermes agent logs
resource: agentmemory://observation/obs_mxnselyt_78c2bd228dbb
tags: ["log analysis", "error debugging", "RuntimeStoreError", "invalid_params", "commandrun"]
timestamp: 2026-12-14T21:31:00.149729+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 3
confidence: 1
---
# Summary

The agent attempted to search the local Hermes agent logs for specific error patterns related to "RuntimeStoreError" or "invalid_params". No relevant log entries were found in the last 5 matches.

## Facts
- Command used: grep -n "RuntimeStoreError\|invalid_params" ~/.hermes/logs/agent.log | tail -5
- The command returned no matches (empty output)
- Exit code was 0

## Concepts
- log analysis
- error debugging
- RuntimeStoreError
- invalid_params

## Files
- `~/.hermes/logs/agent.log`

_Importance: 3 · Confidence: 1_
