---
type: Error
title: bench_harness.py rejects new flags (--thinking/--engine/--ttft-mode)
description: Smoke test of turboquant MLX serve failed on unrecognized CLI arguments
resource: agentmemory://observation/obs_mtbm99fx_d47cb53a0625
tags: ["benchmark harness CLI flags", "argparse unrecognized arguments", "TTFT measurement mode", "thinking mode toggle", "MLX inference server smoke test", "error"]
timestamp: 2026-08-27T14:26:49.482595+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 4
confidence: 1
---
# Summary

The agent tried a short smoke run of /tmp/bench_harness.py against the running turboquant MLX server to exercise new harness flags for thinking mode, engine selection, and TTFT measurement mode. argparse rejected all three flags, meaning the harness has not yet been updated to support them (or the flags are not implemented). The exit code appeared as 0 only because output was piped through tail.

## Facts
- pgrep -f "turboquant_mlx.serve" confirmed the TQ serve process is up on localhost:8000
- Smoke prompt file created at /tmp/smoke.json with one trivial prompt ("Say hi in 3 words.")
- bench_harness.py usage only accepts: --base-url, --model, --prompts, --out, --serve-pid, --max-tokens, --warmup
- Arguments --thinking off, --engine mlx, and --ttft-mode any are unrecognized — argparse error, exit_code reported as 0 because of the pipe to tail -5
- Invocation used python at /opt/homebrew/Caskroom/miniconda/base/bin/python3 and model path /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4

## Concepts
- benchmark harness CLI flags
- argparse unrecognized arguments
- TTFT measurement mode
- thinking mode toggle
- MLX inference server smoke test

## Files
- `/tmp/bench_harness.py`
- `/tmp/smoke.json`

_Importance: 4 · Confidence: 1_
