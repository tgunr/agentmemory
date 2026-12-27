---
type: CommandRun
title: Tailed engine and agentmemory logs showing telemetry and compression failures
description: Ran tail on engine.log and logs/agentmemory.log in compose-ebffed10/agentmemory-3111
resource: agentmemory://observation/obs_my1cwagt_3cb0fc82ad02
tags: ["OpenTelemetry telemetry", "log tailing", "memory compression", "circuit breaker", "garbage collection (GC)", "commandrun"]
timestamp: 2026-12-24T09:25:37.661774+00:00
source: agentmemory
session_id: local-29e64b662543a6672c5300472f5822814b2d84365982ebaf92b4684cd4309cf5
importance: 5
confidence: 1
---
# Summary

A terminal command tailed engine.log and agentmemory.log. engine.log is flooded with OpenTelemetry "layer not found" warnings failing to set parent context for a single trace, while agentmemory.log shows the memory compression pipeline degrading—observations stuck in retry due to compression_timeout and circuit_breaker_open—even as fact memories continue to be saved. Truncated GC info in stderr suggests possible memory pressure alongside the telemetry and compression failures.

## Facts
- engine.log repeatedly logs "[WARN] iii::telemetry with_parent_headers: failed to set parent context" with error "OpenTelemetry layer not found"
- Repeated traceparent: "00-fc4ea290bd62cc5aa027e9702a57b4a8-b6050f82a77cab2e-01" and parent_trace_id: fc4ea290bd62cc5aa027e9702a57b4a8
- agentmemory.log shows observations retained for compression retry with errors "compression_timeout" and "circuit_breaker_open"
- Multiple fact-type memories saved for project "/Users/davec" (e.g., mem_my1cv12d_5894b60fc1f3)
- stderr shows truncated GC info starting with "[644272:0x43916"
- Command ran in /home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111; task_id cron:df2ba22a5941:f0cd9a509f7a4bf6b8be6e19dfbab18a; duration 167ms; status ok

## Concepts
- OpenTelemetry telemetry
- log tailing
- memory compression
- circuit breaker
- garbage collection (GC)

## Files
- `/home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/engine.log`
- `/home/davec/data/agentmemory/compose-state/compose-ebffed10/agentmemory-3111/logs/agentmemory.log`

_Importance: 5 · Confidence: 1_
