---
type: Search
title: Search for context compression engine code in hermes-agent
description: Content search across *.py in /Users/davec/.hermes/hermes-agent for compression engine definitions and fast-jev-compaction
resource: agentmemory://observation/obs_mv2iuyse_034063a7ea5c
tags: ["context compression", "context engine", "compression notification", "fast-jev-compaction", "compaction eval arm", "Python", "search"]
timestamp: 2026-10-10T15:01:12.728562+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 5
confidence: 1
---
# Summary

A content search was run to locate context compression engine implementations and fast-jev-compaction usage in the hermes-agent codebase. The results show the main logic in agent/conversation_compression.py, including notification finalization after durable compression commits, plus an eval arm that ports fast-jev-compaction. This maps where compression behavior and its integration points live.

## Facts
- Search pattern covered def compress(|class ContextCompressor|def compress_now|compression engine|fast-jev|fast_jev|jev compression, returning 30 matches.
- Core implementation lives in /Users/davec/.hermes/hermes-agent/agent/conversation_compression.py, including finalize_context_engine_compression_notification at line 2562, _queue_context_engine_compression_notification at 2549, _notify_context_engine_compression_complete at 2522, and the pending-notification key _PENDING_CONTEXT_ENGINE_NOTIFICATION at 2512.
- conversation_compression.py also filters compression kwargs accepted by engine callables (around line 1743), handles child adoption failures via _swallow (around 1671), and passes boundary_reason="compression" for plugin engine lineage/checkpoints (around 3441).
- The notification helper is called by tui_gateway/methods_tools.py, tui_gateway/methods_session.py, tui_gateway/methods_slash.py, acp_adapter/commands.py, and gateway/slash_commands_session.py, with committed=True/False variants for durable commits.
- evals/compaction/jev_arm.py is a Python port of the MIT-licensed fast-jev-compaction project (github.com/tamaratran/fast-jev-compaction) used as a compaction eval arm.
- evals/compaction/policies.py line 48 comments that the fast-jev-compaction arm uses no summary at all.
- evals/token_accounting/replay_gates.py defines a stub compress(*args, **kwargs) at line 251.

## Concepts
- context compression
- context engine
- compression notification
- fast-jev-compaction
- compaction eval arm
- Python

## Files
- `/Users/davec/.hermes/hermes-agent/agent/conversation_compression.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/jev_arm.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/policies.py`
- `/Users/davec/.hermes/hermes-agent/evals/token_accounting/replay_gates.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_session.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_slash.py`
- `/Users/davec/.hermes/hermes-agent/acp_adapter/commands.py`
- `/Users/davec/.hermes/hermes-agent/gateway/slash_commands_session.py`

_Importance: 5 · Confidence: 1_
