---
type: Observation
title: Viewed TurboQuant MLX serving wedged-diagnostic skill
description: skill_view for turboquant-mlx-serving, references/wedged-diagnostic.md
resource: agentmemory://observation/obs_mta98yej_c995923eacbe
tags: ["TurboQuant MLX serving diagnostics", "wedged server detection", "tq_switch.sh restart procedure", "MLX モデルサービング診断", "observation"]
timestamp: 2026-08-26T15:34:53.993724+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 4
confidence: 1
---
# Summary

A skill_view retrieved the wedged-diagnostic runbook for the turboquant-mlx-serving skill. The document explains how to distinguish a wedged-but-alive TurboQuant MLX server (cheap endpoints respond instantly while generation hangs) from a fully down server, and provides step-by-step restart and verification procedures for the 14B model on port 8080.

## Facts
- Skill name: turboquant-mlx-serving
- File: references/wedged-diagnostic.md (source: /Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/references/wedged-diagnostic.md)
- Wedged-but-alive server: /health and /v1/models return 200 in <0.02s, but /v1/chat/completions hangs at 150s timeout with HTTP=000
- Wedged process signature: ~200% CPU, R state via ps -o pid,pcpu,state
- Down server: /v1/models connection refused immediately, lsof :8080 LISTEN empty
- 14B model runs on port 8080; 27B model on port 8083; mutually exclusive on 32 GB unified memory
- Restart via tq_switch.sh 14, or manual nohup python -m turboquant_mlx.serve with --model qwen3-14b-tq4 --host 127.0.0.1 --port 8080
- Health confirmed by generation endpoint (chat/completions) returning HTTP=200 in ~1-3s, not by /v1/models

## Concepts
- TurboQuant MLX serving diagnostics
- wedged server detection
- tq_switch.sh restart procedure
- MLX モデルサービング診断

## Files
- `references/wedged-diagnostic.md`

_Importance: 4 · Confidence: 1_
