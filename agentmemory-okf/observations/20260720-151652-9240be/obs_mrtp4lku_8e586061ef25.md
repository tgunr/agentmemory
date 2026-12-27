---
type: FileRead
title: Read fetchWithTimeout utility implementation
description: file_read on /Volumes/AI/agentmemory/src/providers/_fetch.ts
resource: agentmemory://observation/obs_mrtp4lku_8e586061ef25
tags: ["fetch timeout", "AbortController", "environment variable configuration", "fileread"]
timestamp: 2026-07-20T20:47:37.273930+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 4
confidence: 1
---
# Summary

Read the _fetch.ts provider file containing the fetchWithTimeout helper. The function wraps the native fetch with an abort-based timeout, using an environment variable or a 60-second default, and supports merging an existing AbortSignal with the timeout controller.

## Facts
- File path: /Volumes/AI/agentmemory/src/providers/_fetch.ts
- Exports fetchWithTimeout function accepting url, init, and optional timeoutMs
- Default timeout reads AGENTMEMORY_LLM_TIMEOUT_MS env var, falling back to 60000 ms
- Uses AbortController and setTimeout to enforce fetch timeout, clearing timeout in finally
- Combines caller signal with timeout signal via AbortSignal.any when provided

## Concepts
- fetch timeout
- AbortController
- environment variable configuration

## Files
- `/Volumes/AI/agentmemory/src/providers/_fetch.ts`

_Importance: 4 · Confidence: 1_
