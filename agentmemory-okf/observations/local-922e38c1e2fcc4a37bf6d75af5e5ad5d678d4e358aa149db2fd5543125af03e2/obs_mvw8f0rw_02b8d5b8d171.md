---
type: Search
title: Grep finds post_tool trigger source usage in agent/*.py
description: Locating where the "post_tool" compaction trigger is defined and invoked
resource: agentmemory://observation/obs_mvw8f0rw_02b8d5b8d171
tags: ["post_tool compaction trigger", "conversation compression", "turn preflight", "trigger_source enum", "compaction events", "search"]
timestamp: 2026-10-31T10:01:57.929675+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 3
confidence: 1
---
# Summary

The agent grepped the agent/ directory for the "post_tool" compaction trigger source and found it referenced in three files: the allowed-trigger enum in compaction_events.py, the trigger parameter docs in conversation_compression.py, and the actual compression invocation inside turn_preflight.py:316. This confirms that post-tool compaction is triggered from the turn preflight path rather than at the tool-call site, and that trigger_source kwarg is named simply `trigger`.

## Facts
- Repository: /Users/davec/.hermes/hermes-agent
- agent/compaction_events.py:39 lists valid trigger sources: "manual", "turn_start_threshold", "pre_api", "post_tool", "idle", "engine_preflight", "overflow"
- agent/conversation_compression.py:4018 documents the `trigger` parameter: "overflow", "pre_api", "post_tool", "idle"
- agent/turn_preflight.py:316 calls compression with messages, system_message, approx_tokens=_real_tokens, task_id=effective_task_id, trigger="post_tool"
- Search scope was --include=*.py under agent/, limited to head -20; exit_code 0
- No matches for the literal `trigger_source="post_tool"` form; only bare "post_tool" string literals exist

## Concepts
- post_tool compaction trigger
- conversation compression
- turn preflight
- trigger_source enum
- compaction events

## Files
- `agent/compaction_events.py`
- `agent/conversation_compression.py`
- `agent/turn_preflight.py`

_Importance: 3 · Confidence: 1_
