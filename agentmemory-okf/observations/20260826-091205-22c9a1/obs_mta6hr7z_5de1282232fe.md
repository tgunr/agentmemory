---
type: Search
title: Search for TurboQuant/tq references across ~/.hermes
description: grep -rn tq14|tq27|tq_switch|TurboQuant in ~/.hermes
resource: agentmemory://observation/obs_mta6hr7z_5de1282232fe
tags: ["TurboQuant-MLX", "local LLM serving", "context length override", "tq_switch", "search"]
timestamp: 2026-08-26T14:17:45.738675+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 5
confidence: 1
---
# Summary

Grepped the Hermes home directory for TurboQuant-related terms and found a local-llm-hermes-serving skill plus quick-command wiring for swapping TurboQuant-MLX servers. The search also surfaced context-length constraints and model paths used by the tq_switch flow.

## Facts
- Skill present at /Users/davec/.hermes/skills/mlops/local-llm-hermes-serving/ with references/hermes-context-length-override.md
- Quick commands /tq14, /tq27, /tg14, /tg27 swap the live TurboQuant-MLX serve instance
- tq_switch.sh script exists; logged "27 test" run with TurboQuant 27 on :8000 and 8 on :8000
- Models referenced: Qwen3.8-27B-tq4-g64 (27B) and qwen3-8b-tq4 (8B)
- Context-length override docs note /tq14 always fails on Qwen2.5-Coder-14B (caps at 32768)
- Config profiles named "TurboQuant (MLX coder)" found in config.yaml backups

## Concepts
- TurboQuant-MLX
- local LLM serving
- context length override
- tq_switch

## Files
- `/Users/davec/.hermes/skills/mlops/local-llm-hermes-serving/SKILL.md`
- `/Users/davec/.hermes/skills/mlops/local-llm-hermes-serving/references/hermes-context-length-override.md`

_Importance: 5 · Confidence: 1_
