---
type: CommandRun
title: Inspect turboquant-mlx work directory and CLI options
description: Explored /Users/davec/MCP_Local/turboquant-mlx-work to identify models and conversion/serve entry points
resource: agentmemory://observation/obs_mt9xm0sd_957d4c65e962
tags: ["turboquant-mlx", "model quantization", "MLX", "CLI help discovery", "converted model artifacts", "commandrun"]
timestamp: 2026-08-26T10:09:08.217509+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

The agent inspected the turboquant-mlx work directory to inventory quantized model artifacts and learn how to invoke conversion and serving tools. The directory holds several Qwen3 and Llama-3.2 quantized variants along with evaluation and switching scripts, but the expected CLI help commands returned empty output, indicating the entry points may need verification or different invocation.

## Facts
- Work directory /Users/davec/MCP_Local/turboquant-mlx-work contains benchmark, evaluate_local.py, llama-1b-eval-local.json, llama-3.2-1b-tq3, push_tq_cmds.py, qwen3-14b-tq4, qwen3-8b-tq4, qwen3-8b-trades-placeholder, tq_switch.sh, tq08.sh, wire_profiles.py, and tq_switch.sh backup files
- The command used VENV=/Users/davec/MCP_Local/turboquant-mlx/.venv/bin/python to query turboquant_mlx.convert and turboquant_mlx.serve --help
- Both turboquant_mlx.convert --help and turboquant_mlx.serve --help produced no output, so the CLI help/entry point may be missing, non-functional, or undocumented

## Concepts
- turboquant-mlx
- model quantization
- MLX
- CLI help discovery
- converted model artifacts

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/benchmark`
- `/Users/davec/MCP_Local/turboquant-mlx-work/evaluate_local.py`
- `/Users/davec/MCP_Local/turboquant-mlx-work/llama-1b-eval-local.json`
- `/Users/davec/MCP_Local/turboquant-mlx-work/llama-3.2-1b-tq3`
- `/Users/davec/MCP_Local/turboquant-mlx-work/push_tq_cmds.py`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-14b-tq4`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-trades-placeholder`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq08.sh`
- `/Users/davec/MCP_Local/turboquant-mlx-work/wire_profiles.py`

_Importance: 3 · Confidence: 1_
