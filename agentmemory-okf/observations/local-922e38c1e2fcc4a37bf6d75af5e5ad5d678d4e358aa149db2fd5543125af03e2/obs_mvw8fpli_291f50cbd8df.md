---
type: Search
title: Locate Ollama num_ctx clamp log message
description: Grep for 'clamped to Ollama num_ctx' in hermes-agent repository
resource: agentmemory://observation/obs_mvw8fpli_291f50cbd8df
tags: ["Ollama num_ctx context window", "compressor window", "agent initialization logging", "grep search", "search"]
timestamp: 2026-10-31T10:02:30.099690+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 2
confidence: 1
---
# Summary

A repository-wide grep for the log message about clamping the compressor window to Ollama's num_ctx returned exactly one Python source location. This pinpoints where that context-window limit is logged during agent initialization.

## Facts
- Search was run with grep -rn "clamped to Ollama num_ctx" --include=*.py . in /Users/davec/.hermes/hermes-agent
- Single match: agent/agent_init_ollama.py line 61
- Matched log string: "Compressor window clamped to Ollama num_ctx: %d -> %d"
- Command exited with code 0 and no errors

## Concepts
- Ollama num_ctx context window
- compressor window
- agent initialization logging
- grep search

## Files
- `agent/agent_init_ollama.py`

_Importance: 2 · Confidence: 1_
