---
type: FileRead
title: Read storage persistence module
description: /Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/storage.ts
resource: agentmemory://observation/obs_mtye4ias_e8ffa6a535da
tags: ["localStorage persistence layer", "event subscriber pattern", "best-effort storage", "fileread"]
timestamp: 2026-09-12T12:57:52.799659+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 2
confidence: 1
---
# Summary

Read the storage.ts persistence layer which centralizes all localStorage reads and writes behind readKey/writeKey. A subscriber pattern via onPersistenceEvent lets telemetry, cross-window sync, or audit logs observe every persisted operation without instrumenting each call site. Typed helpers wrap JSON parsing, booleans, strings, and string arrays with safe fallbacks.

## Facts
- All persisted reads/writes funnel through readKey/writeKey using window.localStorage
- PersistenceEvent interface with op: 'read' | 'remove' | 'write' supports listener subscription via onPersistenceEvent
- Helpers include readJson/writeJson, storedBoolean/persistBoolean, storedString/persistString, storedStringArray/persistStringArray
- Storage failures are caught silently (best-effort) so quota/permission errors never break the UI

## Concepts
- localStorage persistence layer
- event subscriber pattern
- best-effort storage

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/lib/storage.ts`

_Importance: 2 · Confidence: 1_
