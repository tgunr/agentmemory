---
type: Search
title: Search found TurboQuant config across Hermes files
description: Searched /Users/davec/.hermes for turboquant|tq14|tq27 content
resource: agentmemory://observation/obs_mt91wz0w_1e2e1f60b992
tags: ["TurboQuant turboquant-mlx local model provider", "tq_switch.sh mutual exclusion model switching", "Hermes custom provider configuration", "MLX quantized model serving macOS", "search"]
timestamp: 2026-08-25T19:21:51.438373+00:00
source: agentmemory
session_id: 20260825_141931_bb0a47
importance: 6
confidence: 1
---
# Summary

A content search for turboquant|tq14|tq27 across /Users/davec/.hermes returned 50 matches spanning config.yaml, MEMORY.md, SKILL.md, and turboquant-mlx.md reference docs. The results reveal that Hermes uses a custom turboquant provider backed by turboquant-mlx serving quantized MLX models on macOS, with tq14/tq27 quick commands switching between Qwen3-14B and Qwen3-27B models via a mutual-exclusion shell script. This is key operational context for the local model provider setup.

## Facts
- 50 total matches found across 4+ files in /Users/davec/.hermes
- config.yaml defines turboquant provider with default_model /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4
- tq14 command runs tq_switch.sh 14; tq27 command runs tq_switch.sh 27
- tq14 = Qwen3-14B-TQ4 (128K native context, YaRN factor 4.0, Apache 2.0); tq27 = Qwen3.8-27B-tq4-g64 (256K true window)
- TurboQuant serve runs on ports :8080 (14B) and :8083 (27B) via LaunchAgent; only one model at a time on 32GB Mac
- tq_switch.sh at /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh handles mutual exclusion by killing other running turboquant serve processes
- Health endpoint /health can return ok but completions may stall; check ~/Library/Logs/turboquant-*-serve.log

## Concepts
- TurboQuant turboquant-mlx local model provider
- tq_switch.sh mutual exclusion model switching
- Hermes custom provider configuration
- MLX quantized model serving macOS

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/memories/MEMORY.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/local-model-providers/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/local-model-providers/references/turboquant-mlx.md`

_Importance: 6 · Confidence: 1_
