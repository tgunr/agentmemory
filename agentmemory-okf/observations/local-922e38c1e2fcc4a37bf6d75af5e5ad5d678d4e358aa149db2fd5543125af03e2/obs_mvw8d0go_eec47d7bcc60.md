---
type: CommandRun
title: grep max_completion_tokens references in Hermes agent codebase
description: Ran in /Users/davec/.hermes/hermes-agent searching agent/, hermes_cli/, providers/, gateway/, tui_gateway/
resource: agentmemory://observation/obs_mvw8d0go_eec47d7bcc60
tags: ["max_completion_tokens", "OpenAI API parameters", "model metadata", "LLM client parameter mapping", "commandrun"]
timestamp: 2026-10-31T10:00:24.210542+00:00
source: agentmemory
session_id: local-922e38c1e2fcc4a37bf6d75af5e5ad5d678d4e358aa149db2fd5543125af03e2
importance: 4
confidence: 1
---
# Summary

A terminal grep searched the Hermes agent codebase for max_completion_tokens, revealing its use in model metadata parsing, default token limits, auxiliary hooks, and client-side parameter mapping. The results show the parameter is handled alongside max_tokens and max_output_tokens, with special logic forcing max_completion_tokens for newer OpenAI-family models such as gpt-5.x on custom endpoints.

## Facts
- Found 18 references to max_completion_tokens across agent/model_metadata.py, agent/auxiliary_hooks.py, and agent/auxiliary_client.py
- agent/model_metadata.py:420 defines _MAX_COMPLETION_KEYS = ("max_completion_tokens", "max_output_tokens", "max_tokens")
- agent/model_metadata.py:918 uses max_completion_tokens with default 4096 from model top_provider
- agent/auxiliary_client.py maps max_tokens to max_completion_tokens for OpenAI-family models like gpt-5.x custom endpoints via model_forces_max_completion_tokens()
- agent/auxiliary_client.py:7567 filters out max_tokens and max_completion_tokens from kwargs in one location
- Command exited with code 0 and returned output only (no errors)

## Concepts
- max_completion_tokens
- OpenAI API parameters
- model metadata
- LLM client parameter mapping

## Files
- `agent/model_metadata.py`
- `agent/auxiliary_hooks.py`
- `agent/auxiliary_client.py`

_Importance: 4 · Confidence: 1_
