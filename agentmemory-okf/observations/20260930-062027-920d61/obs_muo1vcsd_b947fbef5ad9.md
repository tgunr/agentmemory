---
type: FileRead
title: Read turn_request_assembly.py for API request assembly logic
description: Per-iteration API request assembly for conversation turn loop
resource: agentmemory://observation/obs_muo1vcsd_b947fbef5ad9
tags: ["API request assembly", "Mixture of Agents (MoA) context aggregation", "prompt cache planning", "circular import avoidance", "lazy imports", "fileread"]
timestamp: 2026-09-30T11:56:50.933862+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

Read the turn_request_assembly.py module which handles per-iteration API request assembly in the conversation turn loop. It constructs api_messages from the transcript, appends Mixture of Agents (MoA) context, applies sanitizers, manages prompt-cache planning, prepares persistent-MoA requests, and measures request pressure. The module deliberately avoids circular imports with agent.conversation_loop by using lazy imports.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/agent/turn_request_assembly.py
- Module builds api_messages from transcript, appends MoA context, injects prefills, runs context-engine selection hook and send-time sanitizers
- Canonicalizes for bit-perfect cache prefixes; builds request-local prompt-cache plan LAST after every transcript mutation
- Prepares persistent-MoA request and measures request pressure
- Defines AssembledRequest dataclass with fields: action, api_messages, tools_for_api, _moa_prepared_request, pending_moa_prepared_request, approx_tokens, request_pressure_tokens, total_chars
- Defines _append_moa_context function that runs MoA reference models and aggregates context to last user message, fail-open
- Avoids module-level import of agent.conversation_loop to prevent cycles; loop-internal helpers resolve lazily
- Imports from agent.message_sanitization, agent.usage_anchor, agent.prompt_caching, agent.turn_context

## Concepts
- API request assembly
- Mixture of Agents (MoA) context aggregation
- prompt cache planning
- circular import avoidance
- lazy imports

## Files
- `/Users/davec/.hermes/hermes-agent/agent/turn_request_assembly.py`

_Importance: 5 · Confidence: 1_
