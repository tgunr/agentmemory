---
type: FileRead
title: Memory read on model context and Ollama ports
description: Read lines 10-12 of MEMORY.md about Qwen model wiring and server ports
resource: agentmemory://observation/obs_mt9udtat_d3f8a10da031
tags: ["Hermes LLM context window", "Qwen3-14B-TQ4", "Qwen3.8-27B-tq4-g/64", "Qwen3-8B TQ4", "Ollama profiles config", "turboquant-mlx", "tq_switch.sh", "TurboQuant serve_vlm", "fileread"]
timestamp: 2026-08-26T08:38:46.417692+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 3
confidence: 1
---
# Summary

A memory file read revealed the active model configuration and port assignments for Hermes. It corrects stale port notes and specifies replacement Qwen models with large native context windows, mutual exclusion for the two large models on one 32GB machine, and the need to verify embedding limits.

## Facts
- Hermes needs LLM context greater than 65K; /tq14 was wired to Qwen2.5-Coder-14B, whose 32K hard cap causes it to fail the gate.
- Replacement for /tq14 is Qwen/Qwen3-14B-TQ4 with 128K native context, YaRN factor 4.0, non-gated Apache 2.0 license, converted with --streaming on 32GB.
- /tq27 is Qwen3.8-27B-tq4-g/64 with a 256K true window; TurboQuant serve_vlm underreports 32768, so set context_length to 262144.
- /tq08 is Qwen/Qwen3-8B TQ4, an 8B base/open model converted with the same streaming-TQ4 path and served standalone on port :8008.
- All three model entries are in profiles/ollama/config.yaml.
- 14B and 27B share port :8000 and are mutually exclusive because only one can be resident on a 32GB Mac; switching is done by tq_switch.sh at MCP_Local/turboquant-mlx-work/. The 8B model is independent on :8008 and can run alongside either.
- Earlier notes mentioning :8080 and :8083 are stale; those ports do not exist. Live ports are :8000 for 14B/27B and :8008 for 8B. Verify max_position_embeddings is greater than 65K.
- The read returned lines 10-12 of 18 and was truncated; continue with offset=13.

## Concepts
- Hermes LLM context window
- Qwen3-14B-TQ4
- Qwen3.8-27B-tq4-g/64
- Qwen3-8B TQ4
- Ollama profiles config
- turboquant-mlx
- tq_switch.sh
- TurboQuant serve_vlm
- YaRN
- model context length

## Files
- `/Users/davec/.hermes/memories/MEMORY.md`

_Importance: 3 · Confidence: 1_
