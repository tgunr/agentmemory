---
type: FileRead
title: Read system_prompt.py implementation
description: Inspecting the tiered system prompt construction logic
resource: agentmemory://observation/obs_mto5ppo9_13c400b48b69
tags: ["tiered prompt construction", "prefix caching", "system prompt engineering", "context window management", "fileread"]
timestamp: 2026-09-05T09:04:43.831143+00:00
source: agentmemory
session_id: 20260905_040150_d90bfb
importance: 7
confidence: 1
---
# Summary

The agent read the implementation of build_system_prompt_parts in system_prompt.py to understand how the LLM's system instructions are structured. This reveals a caching strategy designed to maximize prefix reuse by separating static content from highly dynamic content.

## Facts
- The system prompt is constructed using three ordered cache tiers: stable, context, and volatile.
- Stable tier contains identity, guidance, and coding posture (operating brief).
- Context tier contains workspace snapshots, session-stable guidance, and context files.
- Volatile tier contains runtime-mutable elements like skills index, memory, user profile, and timestamp.
- The construction logic uses an agent's context_compressor to scale context-file limits.

## Concepts
- tiered prompt construction
- prefix caching
- system prompt engineering
- context window management

## Files
- `/Users/davec/.hermes/hermes-agent/agent/system_prompt.py`

_Importance: 7 · Confidence: 1_
