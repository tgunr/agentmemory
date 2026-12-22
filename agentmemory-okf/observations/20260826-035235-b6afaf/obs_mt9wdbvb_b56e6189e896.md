---
type: file_edit
title: Added Installation & Wiring Workflow to turboquant-mlx SKILL.md
description: Post-tool-call observation from patch on /Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md
resource: agentmemory://observation/obs_mt9wdbvb_b56e6189e896
tags: ["MLX model quantization (TQ4)", "turboquant_mlx.convert --streaming CLI", "turboquant_mlx.serve invocation", "Hermes provider and quick_command wiring", "tq_switch.sh multi-model switching", "Qwen/Qwen3-8B base model conversion", "file_edit"]
timestamp: 2026-08-26T09:34:23.061246+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 6
confidence: 1
---
# Summary

A patch operation added an Installation & Wiring Workflow section to the turboquant-mlx-serving SKILL.md. The workflow documents how to convert Qwen3-8B base model to TQ4 quantization using the correct CLI entrypoint, serve it with turboquant_mlx.serve on port 8000, wire it into Hermes provider entries and quick_commands across multiple profiles, and manage multi-model switching via tq_switch.sh on a memory-constrained 32GB Mac. This matters because it standardizes the conversion, serving, and integration process while preventing common failures like port mismatches between server and provider.

## Facts
- Tool: patch (mode: replace) applied to SKILL.md at /Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md
- Added ~100-line "Installation & Wiring Workflow" section covering base model selection, TQ4 conversion, serving, Hermes wiring, and multi-model switching
- Correct convert CLI entrypoint: turboquant_mlx.convert --streaming (convert_streaming.py module has no CLI and exits silently if invoked via -m)
- Convert command example: python -m turboquant_mlx.convert --streaming --hf-path Qwen/Qwen3-8B --mlx-path .../qwen3-8b-tq4 --bits 4 --group-size 64
- Serve entrypoint: turboquant_mlx.serve (NOT serve_vlm, which is the 27B VLM path); flags include --prompt-concurrency 1 --metal-cache-limit-gb 4
- Provider and serve ports must match (common failure: serve on :8008, provider points at :8000); example port 8000
- Hermes wiring requires both turboquantNN provider entry and /tqNN quick_command in each profile (default, develop, ollama), plus /tqNN-stop
- Context length: 131072; verify max_position_embeddings > 65K, model.safetensors, config.json, tokenizer files
- Multi-model on 32GB Mac uses switch pattern (tq_switch.sh), not coexistence; only one model resident at a time on :8000
- Prefer base models over instruct variants when base is open/ungated (e.g., Qwen/Qwen3-8B); instruct models above ~7B are typically gated on HF

## Concepts
- MLX model quantization (TQ4)
- turboquant_mlx.convert --streaming CLI
- turboquant_mlx.serve invocation
- Hermes provider and quick_command wiring
- tq_switch.sh multi-model switching
- Qwen/Qwen3-8B base model conversion

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md`

_Importance: 6 · Confidence: 1_
