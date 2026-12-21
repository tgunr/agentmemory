---
type: FileRead
title: Read fetchWithTimeout utility from _fetch.ts
description: /Volumes/AI/agentmemory/src/providers/_fetch.ts
resource: agentmemory://observation/obs_mrtoi8g2_cd384684fea2
tags: ["fetch timeout", "AbortController", "AbortSignal.any", "TypeScript", "environment variable configuration", "fileread"]
timestamp: 2026-07-20T20:30:13.818572+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 3
confidence: 1
---
# Summary

The agent read a TypeScript utility that wraps native fetch with a configurable timeout and abort-signal composition. It reads AGENTMEMORY_LLM_TIMEOUT_MS (default 60s), creates an AbortController, merges any existing init.signal with AbortSignal.any, and ensures the timeout is cleared after the request settles.

## Facts
- File contains a 19-line TypeScript function fetchWithTimeout (594 bytes)
- Default timeout is 60000ms, sourced from AGENTMEMORY_LLM_TIMEOUT_MS env var via getEnvVar
- Uses AbortController and AbortSignal.any to merge an optional caller signal with the timeout signal
- Timeout is cleared in a finally block after fetch settles

## Concepts
- fetch timeout
- AbortController
- AbortSignal.any
- TypeScript
- environment variable configuration

## Files
- `/Volumes/AI/agentmemory/src/providers/_fetch.ts`

_Importance: 3 · Confidence: 1_
