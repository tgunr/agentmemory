---
type: FileRead
title: Read agent memory event trigger registration file
description: src/triggers/events.ts
resource: agentmemory://observation/obs_mrto1rsj_ff092981d35a
tags: ["event trigger registration", "agent memory session lifecycle", "durable subscriber", "メモリイベントトリガー", "fileread"]
timestamp: 2026-07-20T20:17:25.744076+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 5
confidence: 1
---
# Summary

Read the events.ts trigger registration file to understand how the agent memory system wires session lifecycle events (started, observation, stopped) into its SDK. The file maps external topics to internal memory functions like mem::observe, mem::context, mem::summarize, slot-reflection, and graph extraction.

## Facts
- File path: /Volumes/AI/agentmemory/src/triggers/events.ts
- Exports registerEventTriggers(sdk: ISdk, kv: StateKV): void
- Registers event::session::started handler that resolves session title via resolveSessionTitle, creates Session record, stores it in KV, and triggers mem::context
- Registers event::observation handler that forwards HookPayload to mem::observe
- Registers event::session::stopped handler that triggers mem::summarize, conditionally runs mem::slot-reflect if isReflectEnabled() and mem::graph-extract if isGraphExtractionEnabled()
- Uses durable:subscriber triggers with topics agentmemory.session.started, agentmemory.observation, agentmemory.session.stopped

## Concepts
- event trigger registration
- agent memory session lifecycle
- durable subscriber
- メモリイベントトリガー

## Files
- `/Volumes/AI/agentmemory/src/triggers/events.ts`

_Importance: 5 · Confidence: 1_
