---
type: Search
title: Search for KV list and SDK trigger patterns
description: Scanning src directory for key-value operations and function triggers
resource: agentmemory://observation/obs_mt5kaq7p_e1d66b394dc5
tags: ["Key-Value Store", "Function Triggering", "Memory Lifecycle Management", "SDK pattern", "mem:: namespace", "search"]
timestamp: 2026-08-23T08:45:21.587624+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 7
confidence: 1
---
# Summary

The search identified the core architectural pattern for data retrieval (KV store listing) and task orchestration (SDK triggers). This reveals how the system manages memory lifecycle, crystallization, and background processing tasks.

## Facts
- Found 50 matches across multiple files using patterns: kv.list, sdk.trigger, and function_id exports.
- `sdk.trigger` is used to invoke internal functions like "mem::auto-forget", "mem::lesson-decay-sweep", "mem::insight-decay-sweep", "mem::crystallize", "mem::enrich-window", and "mem::consolidate-pipeline".
- `kv.list` is the primary method for retrieving collections such as Memory, ActionEdge, Crystal, Action, CompressedObservation, Lease, Signal, Session, AuditEntry, Lesson, and Sketch.

## Concepts
- Key-Value Store
- Function Triggering
- Memory Lifecycle Management
- SDK pattern
- mem:: namespace

## Files
- `/Users/davec/MCP_Local/agentmemory/src/index.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/crystallize.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/sliding-window.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/leases.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/signals.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/auto-forget.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/consolidate.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/timeline.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/disk-size-manager.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/working-memory.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/audit.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/lessons.ts`
- `/Users/davec/MCP_Local/agentmemory/src/functions/sketches.ts`

_Importance: 7 · Confidence: 1_
