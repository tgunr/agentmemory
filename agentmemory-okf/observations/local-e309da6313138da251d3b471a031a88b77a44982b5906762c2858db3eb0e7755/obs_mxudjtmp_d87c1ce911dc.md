---
type: CommandRun
title: Search fallback provider references in agent modules
description: grep across conversation loop, turn recovery, runtime overrides, and runtime helpers
resource: agentmemory://observation/obs_mxudjtmp_d87c1ce911dc
tags: ["fallback providers", "turn recovery", "agent runtime helpers", "commandrun"]
timestamp: 2026-12-19T12:09:32.353034+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 3
confidence: 1
---
# Summary

The grep located fallback-provider handling in turn recovery and agent runtime helpers, including comments referencing issues #71633 and #20465. The other two searched files did not contain matching references.

## Facts
- Command searched agent/conversation_loop.py, agent/turn_recovery.py, agent/runtime_overrides.py, and agent/agent_runtime_helpers.py.
- Matches found in agent/turn_recovery.py at lines 1704, 1901, and 1922.
- Matches found in agent/agent_runtime_helpers.py at lines 952, 953, and 1869.
- No matches were shown for agent/conversation_loop.py or agent/runtime_overrides.py.
- Exit code was 0 with no error.

## Concepts
- fallback providers
- turn recovery
- agent runtime helpers

## Files
- `agent/turn_recovery.py`
- `agent/agent_runtime_helpers.py`

_Importance: 3 · Confidence: 1_
