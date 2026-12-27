---
type: file_edit
title: Update MEMORY.md with live TurboQuant model/port routing
description: Patch to Hermes memory correcting 14B/27B/8B model assignments and actual serving ports
resource: agentmemory://observation/obs_mt9uec5q_136d59ff26ac
tags: ["TurboQuant MLX", "LLM context window", "model routing", "port mismatch", "Ollama profiles", "YaRN", "memory notes", "file_edit"]
timestamp: 2026-08-26T08:39:10.860150+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

A memory patch corrected outdated model/port routing after a live-system check revealed the 14B TQ4 actually serving on :8080 while config and tq_switch.sh still target :8000. The note also documents the new Qwen3-14B-TQ4 replacement for the 32K-cap Qwen2.5-Coder-14B and the 27B/8B context settings. This matters because Hermes' turboquant provider would otherwise point at a dead or mismatched endpoint.

## Facts
- Replaced stale note in /Users/davec/.hermes/memories/MEMORY.md: /tq14 14B was wired to Qwen2.5-Coder-14B (32K hard cap, fails the 65K context gate); replacement is Qwen/Qwen3-14B-TQ4 (128K native, YaRN factor 4.0, non-gated Apache 2.0, convert with --streaming on 32GB).
- /tq27 = Qwen3.8-27B-tq4-g/64 with a 256K true window; TurboQuant serve_vlm underreports 32768 so context_length must be set to 262144.
- /tq08 = Qwen/Qwen3-8B TQ4 (8B base/open model) converted via the same streaming-TQ4 path and served standalone on :8008.
- All three model entries are listed in profiles/ollama/config.yaml.
- Live ports verified 2026-08-25: the 14B TQ4 actually runs on :8080 via a manual turboquant_mlx.serve process; the :8000 target in tq_switch.sh is dead/mismatched.
- 8B TQ4 is live on :8008 via /tq08; the 27B (serve_vlm, LaunchAgent com.turboquant.serve) targets :8000 but was not running at check time.
- Config/provider blocks still declare :8000 for the 14B/27B turboquant provider and tq_switch.sh flips them to :8000, which does not match the live :8080 14B process.
- To make Hermes' turboquant provider hit the live 14B, either restart via tq_switch.sh (brings 14B up on :8000, killing :8080) or repoint provider/api to :8080; verify max_position_embeddings > 65K.

## Concepts
- TurboQuant MLX
- LLM context window
- model routing
- port mismatch
- Ollama profiles
- YaRN
- memory notes

## Files
- `/Users/davec/.hermes/memories/MEMORY.md`

_Importance: 5 · Confidence: 1_
