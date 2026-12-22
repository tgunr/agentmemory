---
type: CommandRun
title: max_tokens usage in agent/context_compressor.py
description: grep results showing max_tokens handling and context_length assignment
resource: agentmemory://observation/obs_mvw8bcky_904e4b8068f5
tags: ["context compression", "max_tokens", "token budget", "context window", "commandrun"]
timestamp: 2026-10-31T09:59:06.606116+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 5
confidence: 1
---
# Summary

Ran grep on agent/context_compressor.py to investigate how max_tokens and max_completion_tokens are used. Found that the ContextCompressor treats max_tokens as an output-token reservation carved out of the context window, with None meaning no reservation. The effective input budget is context_length minus max_tokens. This is relevant for understanding token budget management across model switches and summary calls.

## Facts
- File agent/context_compressor.py contains 40+ references to max_tokens
- Line 833: comment states NEVER add a max_tokens wire cap on the summary call
- _coerce_max_tokens (line 2741) normalizes max_tokens to positive int or None for no reservation
- _effective_input_window (line 2771) computes context_length - (max_tokens or 0)
- max_tokens=None means unspecified; keeps existing output reservation
- self.context_length is assigned at line 2690 in update method (line 2685)
- Line 3811: Anthropic/NIM wires forward max_tokens and a hard cap truncates summaries

## Concepts
- context compression
- max_tokens
- token budget
- context window

## Files
- `agent/context_compressor.py`

_Importance: 5 · Confidence: 1_
