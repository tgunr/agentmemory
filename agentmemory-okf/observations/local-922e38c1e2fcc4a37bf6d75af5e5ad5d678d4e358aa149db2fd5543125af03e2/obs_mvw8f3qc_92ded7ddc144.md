---
type: FileRead
title: Read post-tool compression logic in turn_preflight.py
description: sed lines 250-330 of agent/turn_preflight.py
resource: agentmemory://observation/obs_mvw8f3qc_92ded7ddc144
tags: ["post-tool context compression", "token usage anchor", "conversation history pruning", "fileread"]
timestamp: 2026-10-31T10:02:01.761717+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 5
confidence: 1
---
# Summary

Read lines 250-330 of agent/turn_preflight.py to understand the post-tool-call compression decision flow. The code resolves real token usage from an anchor, falls back to prompt tokens or a route-aware rough estimate, then conditionally compresses context via _compress_context with trigger="post_tool" while managing overflow warning deduplication.

## Facts
- Code defines _verdict(end_turn) returning PostToolCompressionVerdict with messages, active_system_prompt, conversation_history, compression_attempts, final_response, turn_exit_reason, current_turn_user_idx
- Compression is skipped when compressor.awaiting_real_usage_after_compression is True
- Real token count resolves via anchored_context_tokens, then last_prompt_tokens (>0), then 0 for -1 sentinel, else route-aware rough estimate via _midturn_request_pressure_tokens
- Compression runs when compression_enabled, attempts < max, not awaiting usage, and compressor.should_compress(_real_tokens)
- Calls agent._compress_context(messages, system_message, approx_tokens=_real_tokens, task_id=..., trigger="post_tool")
- Clears overflow warning dedup (_clear_overflow_warn) before compressing so future blocked turns can warn again
- Deterministic tool-result-only prune is committed only when the engine returns a NEW list; conversation_history is never rebuilt for it
- References issues #96995, #97602, #12026

## Concepts
- post-tool context compression
- token usage anchor
- conversation history pruning

## Files
- `/Users/davec/.hermes/hermes-agent/agent/turn_preflight.py`

_Importance: 5 · Confidence: 1_
