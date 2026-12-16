---
type: file_edit
title: Update TTFT documentation for reasoning models
description: Adding caveats for Qwen3-family models in SKILL.md
resource: agentmemory://observation/obs_mtbm840t_5b5763a39dc0
tags: ["TTFT (time-to-first-token)", "reasoning models", "Qwen3", "LLM inference benchmarking", "prompt prefill", "file_edit"]
timestamp: 2026-08-27T14:25:55.802972+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 4
confidence: 1
---
# Summary

Updated the LLM inference benchmark documentation to warn users about how reasoning models (like Qwen3) affect TTFT measurements. This prevents confusion when TTFT reports as null during the thinking phase.

## Facts
- Qwen3-family models stream a 'reasoning' block with empty 'content' during thinking.
- TTFT may appear as null during the thinking phase unless thinking is disabled or --ttft-mode any is used.
- Reference documentation for this behavior is located in references/reasoning-model-ttft.md.

## Concepts
- TTFT (time-to-first-token)
- reasoning models
- Qwen3
- LLM inference benchmarking
- prompt prefill

## Files
- `/Users/davec/.hermes/skills/mlops/local-llm-inference-benchmark/SKILL.md`

_Importance: 4 · Confidence: 1_
