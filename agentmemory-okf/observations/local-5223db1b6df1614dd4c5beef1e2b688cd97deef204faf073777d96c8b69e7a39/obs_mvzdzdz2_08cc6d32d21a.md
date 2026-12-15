---
type: discovery
title: Retrieve Memory Sessions
description: Listing historical agent memory sessions
resource: agentmemory://observation/obs_mvzdzdz2_08cc6d32d21a
tags: ["memory sessions", "system hooks", "post_tool_call", "telemetry", "discovery"]
timestamp: 2026-11-02T15:01:04.701108+00:00
source: agentmemory
session_id: local-5223db1b6df1614dd4c5beef1e2b688cd97deef204faf073777d96c8b69e7a39
importance: 3
confidence: 1
---
# Summary

The tool call retrieved the history of previous memory sessions. This reveals patterns of empty sessions caused by system hook triggers lacking sufficient telemetry or tool execution details.

## Facts
- Retrieved a list of previous memory sessions with metadata including ID, status, and observation count.
- Identified several sessions associated with /Users/davec/.hermes/hermes-agent.
- Noted sessions (e.g., cb731076e754, 4afa7bb58641) that contained only system hook triggers without actionable tool data or file modifications.
- Found sessions for other projects including /Volumes/davec and /Users/davec/projects/UV/Love State.

## Concepts
- memory sessions
- system hooks
- post_tool_call
- telemetry

## Files
- `/Users/davec/.hermes/hermes-agent`
- `/Volumes/davec`
- `/Users/davec/projects/UV/Love State`

_Importance: 3 · Confidence: 1_
