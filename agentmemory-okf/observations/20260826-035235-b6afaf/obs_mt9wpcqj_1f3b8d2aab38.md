---
type: FileRead
title: Read TurboQuant-MLX SKILL.md troubleshooting notes (lines 230-248)
description: /Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md
resource: agentmemory://observation/obs_mt9wpcqj_1f3b8d2aab38
tags: ["TurboQuant-MLX serving", "QJL correction", "Metal kernel bug", "editable install shadowing", "CRLF line endings", "Qwen3 reasoning models", "背景プロセス管理", "fileread"]
timestamp: 2026-08-26T09:43:44.055912+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

Read lines 230-248 of the TurboQuant-MLX serving skill document, which catalogs known issues and workarounds including Hermes terminal background-wrapper rejection, QJL/fast=True limitations, Metal kernel KV cache deadlocks for TQ4, editable-install shadowing, background process duplication, CRLF script failures, and Qwen3 reasoning-model empty-content behavior. The section ends with references to flag and multi-model wiring docs.

## Facts
- Hermes terminal rejects nohup/setsid wrappers at the command layer; use terminal(background=true, notify_on_complete=true) and poll with process(action='poll')
- fast=True disables QJL correction as a workaround; real fix is a TurboQuant-MLX update for Qwen3 QJL kernel
- KV quantization is broken for TQ4 models: TurboQuantKVCache.__init__ deadlock is a Metal kernel bug; use standard cache
- Editable installs shadow source tree via __editable___*.pth in site-packages; patching serve.py may not take effect
- Background process duplicates can occur; clean up with pkill -f "turboquant_mlx.serve" and start one process via tq_switch.sh with nohup + log path
- CRLF line endings break bash scripts with invalid option/command not found/syntax error; fix with tr -d '\r' and bash -n
- Qwen3 reasoning models emit reasoning and keep content empty until thinking ends; short max_tokens causes content: null with finish_reason: length
- References: references/tq-serve-flags.md and references/multi-model-wiring.md

## Concepts
- TurboQuant-MLX serving
- QJL correction
- Metal kernel bug
- editable install shadowing
- CRLF line endings
- Qwen3 reasoning models
- 背景プロセス管理

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md`

_Importance: 5 · Confidence: 1_
