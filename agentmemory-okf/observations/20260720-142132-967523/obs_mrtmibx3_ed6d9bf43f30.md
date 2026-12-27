---
type: FileRead
title: StateKV wrapper class for SDK state operations
description: /Volumes/AI/agentmemory/src/state/kv.ts
resource: agentmemory://observation/obs_mrtmibx3_ed6d9bf43f30
tags: ["state management", "SDK wrapper", "KV store", "fileread"]
timestamp: 2026-07-20T19:34:19.091407+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 2
confidence: 1
---
# Summary

Read the StateKV implementation, a thin typed wrapper around the SDK's state functions. Each method delegates to sdk.trigger with the corresponding function_id and payload shape. No surprises or issues observed.

## Facts
- StateKV class wraps ISdk trigger calls for state::get, state::set, state::update, state::delete, state::list
- get returns T | null, set returns T, update takes ops array of {type, path, value?}, delete returns void, list returns T[]
- 47 lines, 1321 bytes, not truncated

## Concepts
- state management
- SDK wrapper
- KV store

## Files
- `/Volumes/AI/agentmemory/src/state/kv.ts`

_Importance: 2 · Confidence: 1_
