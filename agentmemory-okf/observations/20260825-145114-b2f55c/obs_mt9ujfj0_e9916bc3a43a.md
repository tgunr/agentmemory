---
type: file_edit
title: Documented Pitfalls 9-11 in turboquant-mlx-run SKILL.md
description: Appending streaming-convert, gated HF repo, and cache hardlink notes to the mlops skill
resource: agentmemory://observation/obs_mt9ujfj0_e9916bc3a43a
tags: ["turboquant-mlx", "MLX model quantization TQ4", "streaming conversion", "HuggingFace gated repos", "hardlinks and disk usage", "file_edit"]
timestamp: 2026-08-26T08:43:08.504399+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

Pitfalls 9-11 were appended to the turboquant-mlx-run skill to prevent three recurring failure modes: a silent no-op when calling convert_streaming as a module, gated HuggingFace instruct repos blocking anonymous downloads, and confusion from hardlink-inflated cache du. The notes make the correct convert --streaming invocation and safe cleanup conditions explicit, directly preventing OOM and wasted disk work.

## Facts
- turboquant_mlx/convert_streaming.py exposes only a function convert_streaming(...), not an argparse main; invoking it as a module exits 0 silently with no output and no output dir, appearing as success.
- Correct invocation is the --streaming flag on the convert module: python -m turboquant_mlx.convert --streaming --hf-path <model> --mlx-path <work>/qwen3-8b-tq4 --bits 4 --group-size 64
- Verify a streaming convert by log lines [INFO] Streaming TurboQuant convert:, Quantized N Linear layers, and Quantized + streamed in Xs (Y GB ...); empty log plus missing dir means wrong module was used.
- No HF token on this machine: anonymous resolve of gated repos returns 401 Invalid username or password, while hf_hub API search still returns 200.
- *-Instruct variants are usually gated (Qwen/Qwen3-8B-Instruct returns 401) while the base is open (Qwen/Qwen3-8B returns 307 redirect and anonymous download works); prefer the base for 7-10B targets.
- Openness check uses curl -s -o /dev/null -w "%{http_code}" against .../resolve/main/config.json, where 200/307 is open and 401 is gated.
- huggingface_hub dedupes files across sibling repos via hardlinks, so du of ~/.cache/huggingface/hub over-reports (e.g. 183 GB reported while three 28 GB dirs share most blobs).
- Deleting three 28 GB model dirs may free only ~2 GB in df while cache du drops sharply, which is expected behavior, not an error.
- Raw HF source weights are safe to delete with rm -rf ~/.cache/huggingface/hub/models--<Org>--<Model> only after the TQ4 output exists and serves, after verifying model-*.safetensors sizes and no live serve dependency.
- Before deleting, check for active references in config.yaml / tq_switch.sh for the model id and only remove dirs with 0 active references.
- Streaming conversion bounds peak RAM to roughly one layer (few hundred MB); verified on Qwen/Qwen2.5-Coder-14B 4-bit at ~9 GB peak, versus ~35 GB peak and silent kill without it.

## Concepts
- turboquant-mlx
- MLX model quantization TQ4
- streaming conversion
- HuggingFace gated repos
- hardlinks and disk usage

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-run/SKILL.md`

_Importance: 5 · Confidence: 1_
