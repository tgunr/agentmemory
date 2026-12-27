---
type: FileRead
title: Read config.ts environment helper functions
description: Lines 345-374 of 731 in agentmemory config module
resource: agentmemory://observation/obs_mwuuylkr_b794431d2854
tags: ["environment variable configuration", "session sweep settings", "config.ts", "fileread"]
timestamp: 2026-11-24T15:37:12.891752+00:00
source: agentmemory
session_id: local-b14ba7ef814b8479d5b8238fd79d83c845bb8ed4dbd93bc10e60a97cbfbd5ea2
importance: 3
confidence: 1
---
# Summary

Read a slice of config.ts revealing environment-variable merging helpers and session sweep / idle finalize configuration. The module merges file-based env, process.env, and overrides, then exposes typed getters for provider keys and sweep timing defaults.

## Facts
- File: /Users/davec/MCP_Local/agentmemory/src/config.ts
- Read lines 345-374 via read_file (offset 345, limit 30), 43ms duration, status ok
- File has 731 total lines, 27920 bytes, content was truncated
- Functions exposed: getEnvVar, getProviderKey, isSessionSweepEnabled, getSessionSweepStaleHours, getFinalizeIdleMs
- isSessionSweepEnabled checks AGENTMEMORY_SESSION_SWEEP_ENABLED !== "false"
- getSessionSweepStaleHours parses AGENTMEMORY_SESSION_SWEEP_STALE_HOURS, defaults to 24
- getFinalizeIdleMs parses AGENTMEMORY_FINALIZE_IDLE_MS, defaults to 120000

## Concepts
- environment variable configuration
- session sweep settings
- config.ts

## Files
- `/Users/davec/MCP_Local/agentmemory/src/config.ts`

_Importance: 3 · Confidence: 1_
