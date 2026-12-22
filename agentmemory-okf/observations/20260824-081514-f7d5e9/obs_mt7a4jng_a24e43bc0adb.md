---
type: Error
title: Curator write_file refused for user-owned skill
description: skill_manage action write_file blocked for 'turboquant-mlx-run'
resource: agentmemory://observation/obs_mt7a4jng_a24e43bc0adb
tags: ["curator skill management", "context_length override", "TurboQuant MLX", "Hermes agent model initialization", "error"]
timestamp: 2026-08-24T13:36:09.337998+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 5
confidence: 1
---
# Summary

The curator attempted to autonomously write a troubleshooting document about Hermes rejecting the TurboQuant 27B model due to an underreported context_length, but skill_manage refused the write because the skill 'turboquant-mlx-run' is user-owned (created_by=None) and not curator-managed. The document describes that turboquant_mlx.serve_vlm omits context_length from /v1/models, causing Hermes to fall back to 32768 and fail its 64K minimum; the fix requires setting context_length: 262144 in config.yaml and resetting the Hermes session.

## Facts
- skill_manage with action write_file attempted to write references/hermes-context-length-override.md
- Write refused: skill 'turboquant-mlx-run' is not curator-managed (created_by=None)
- User-owned skills are off-limits to autonomous curation
- Suggested remediation: run `hermes curator adopt turboquant-mlx-run` to opt the skill in
- Documented issue: turboquant_mlx.serve_vlm does not return context_length on /v1/models; Hermes defaults to 32768 and hard-rejects below 64K
- Qwen3.8-27B-tq4-g64 true max_position_embeddings is 262144; fix is context_length: 262144 in turboquant provider block
- Qwen2.5-Coder-14B caps at 32768 natively and cannot work with Hermes locally

## Concepts
- curator skill management
- context_length override
- TurboQuant MLX
- Hermes agent model initialization

## Files
- `references/hermes-context-length-override.md`

_Importance: 5 · Confidence: 1_
