---
type: Search
title: Locate withKeyedLock function definitions
description: Grep in /opt/mcp/agentmemory src/ for withKeyedLock
resource: agentmemory://observation/obs_mxud5ki2_1597e3a035d5
tags: ["keyed mutex", "concurrency control", "per-key locking", "search"]
timestamp: 2026-12-19T11:58:27.338777+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 2
confidence: 0.9
---
# Summary

Searched the codebase for the keyed lock helper functions. Both withKeyedLock (singular) and withKeyedLocks (plural, accepting an array of keys) are defined in src/state/keyed-mutex.ts, indicating a keyed mutex utility used for per-key concurrency control.

## Facts
- Found in src/state/keyed-mutex.ts at line 26: export function withKeyedLock<T>
- Found in src/state/keyed-mutex.ts at line 61: export function withKeyedLocks<T>(keys: string[], fn: () => Promise<T>): Promise<T>

## Concepts
- keyed mutex
- concurrency control
- per-key locking

## Files
- `src/state/keyed-mutex.ts`

_Importance: 2 · Confidence: 0.9_
