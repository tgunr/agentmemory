---
type: FileRead
title: Read chat completion helpers
description: Inspecting timeout and watchdog logic in agent helpers
resource: agentmemory://observation/obs_mwfex8it_44d4357c2d57
tags: ["watchdog timeouts", "reasoning effort", "TTFB (Time to First Byte)", "SSE (Server-Sent Events) streaming", "error handling", "fileread"]
timestamp: 2026-11-13T20:11:42.816294+00:00
source: agentmemory
session_id: local-0ec0d3ac224d8adcd6a82eb78de45b58cb58c5fb62230303736c5f898b49d4c5
importance: 5
confidence: 1
---
# Summary

The user inspected the implementation of chat completion helpers to understand how timeouts and watchdogs are handled, specifically for high-effort reasoning models and Codex-style streaming requests. This is critical for diagnosing why requests might be killed prematurely or how the agent handles long latencies.

## Facts
- HIGH_EFFORT_SILENCE_FLOOR_SECONDS is set to 300.0 for high-reasoning models.
- CODEX_FIRST_PROGRESS_TIMEOUT_SECONDS is set to 300.0 to handle long server-side reasoning delays.
- _resolve_nonstream_watchdogs manages stale-call timeouts and Codex-specific failure modes (TTFB and event-idle gaps).

## Concepts
- watchdog timeouts
- reasoning effort
- TTFB (Time to First Byte)
- SSE (Server-Sent Events) streaming
- error handling

## Files
- `~/.hermes/hermes-agent/agent/chat_completion_helpers.py`

_Importance: 5 · Confidence: 1_
