---
type: Error
title: Patch to turboquant-mlx-run skill refused: not curator-managed
description: Attempted to add Pitfall 9 about Hermes context-length underreporting
resource: agentmemory://observation/obs_mt7a4jlp_c905e03cbf91
tags: ["skill curation", "curator-managed skills", "context length override", "TurboQuant-MLX", "Hermes Agent", "error"]
timestamp: 2026-08-24T13:36:09.263599+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 5
confidence: 1
---
# Summary

The autonomous curator attempted to patch the user-owned turboquant-mlx-run skill to add Pitfall 9 documentation about context-length underreporting, but the operation was refused because the skill has created_by=None and is not curator-managed. To apply this content, the skill must first be adopted via `hermes curator adopt turboquant-mlx-run`, or the user must edit it manually.

## Facts
- skill_manage action=patch on skill "turboquant-mlx-run" failed with error: skill is not curator-managed (created_by=None); user-owned skills are off-limits to autonomous curation.
- Remediation offered: run `hermes curator adopt turboquant-mlx-run` to opt the skill into curator management.
- The attempted patch content covered Pitfall 9: TurboQuant-MLX serve/serve_vlm does not advertise context length on /v1/models; strict clients like Hermes enforce ≥64K and fall back to OpenAI default 32768, hard-rejecting the model.
- Fix documented: declare true native window in client config; Qwen3.8-27B (qwen3_5 VLM, hybrid-attention) has 262144 max_position_embeddings; Qwen2.5-Coder-14B genuinely caps at 32768 and cannot satisfy Hermes 64K floor.
- Hermes config: turboquant provider block, models keyed by exact served id (both absolute weights path and repo id), set context_length, then /reset session; avoid hermes config set for slash-containing keys.
- Reference file: references/hermes-context-length-override.md.

## Concepts
- skill curation
- curator-managed skills
- context length override
- TurboQuant-MLX
- Hermes Agent

## Files
- `turboquant-mlx-run`
- `references/hermes-context-length-override.md`

_Importance: 5 · Confidence: 1_
