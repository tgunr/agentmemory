---
type: FileRead
title: Read turboquant-mlx-serving SKILL.md troubleshooting notes (lines 320-337)
description: Read offset 320 limit 18, truncated (11 more lines remain)
resource: agentmemory://observation/obs_mta9bd0b_a0020945c6d5
tags: ["turboquant MLX serving", "port mismatch troubleshooting", "background process management", "editable install shadowing", "KV cache quantization", "fileread"]
timestamp: 2026-08-26T15:36:46.232932+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 4
confidence: 1
---
# Summary

Read lines 320-337 of SKILL.md containing operational troubleshooting guidance for the turboquant MLX serving skill, covering port mismatch detection, background process management in Hermes, fast=True caveats, TQ4 KV cache breakage, editable install shadowing, and duplicate process cleanup. File is truncated with 11 lines remaining.

## Facts
- Config-declared port may be dead while a manual turboquant_mlx.serve runs on a different live port; probe ports 8000, 8008, 8080, 8083 with curl to /v1/models
- pgrep -fl "turboquant_mlx.serve" reveals the actual --port each serve process uses
- Reconcile port mismatches by restarting via tq_switch.sh or repointing provider api/base_url to the live port
- Hermes terminal rejects nohup/setsid wrappers; use terminal(background=true, notify_on_complete=true) and poll with process(action='poll')
- fast=True disables QJL correction as a workaround; real fix is a TurboQuant-MLX QJL kernel update for Qwen3
- KV quantization is broken for TQ4 models due to TurboQuantKVCache.__init__ Metal kernel deadlock
- Editable installs shadow source tree via __editable___*.pth in site-packages
- Clean duplicate background serves with pkill -f "turboquant_mlx.serve" then start one process via tq_switch.sh

## Concepts
- turboquant MLX serving
- port mismatch troubleshooting
- background process management
- editable install shadowing
- KV cache quantization

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md`

_Importance: 4 · Confidence: 1_
