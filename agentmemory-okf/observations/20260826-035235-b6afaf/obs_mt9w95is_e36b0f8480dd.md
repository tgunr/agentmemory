---
type: FileRead
title: Read TurboQuant-MLX serving troubleshooting skill doc
description: SKILL.md documenting hang patterns, root causes, and diagnostic workflow
resource: agentmemory://observation/obs_mt9w95is_e36b0f8480dd
tags: ["TurboQuant-MLX serving", "KV cache deadlock", "Metal buffer cache", "QJL correction kernel", "MLX", "fileread"]
timestamp: 2026-08-26T09:31:08.210328+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

Read a troubleshooting skill document for TurboQuant-MLX serving that catalogs three common server hang patterns with symptoms, root causes, fixes, and a diagnostic workflow. The document covers QJL kernel deadlocks, KV cache initialization deadlocks from quantization flags, and Metal cache limit exhaustion, providing specific code patches and CLI flag changes.

## Facts
- File read: /Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md
- Pattern 1: QJL Correction Kernel Deadlock — serve.py line ~444 calls load_turboquant without fast=True, deadlocking on Qwen3-14B TQ4; fix: add fast=True
- Pattern 2: TurboQuantKVCache.__init__ deadlock — KV quantization flags (--kv-k-bits 8 --kv-v-bits 3 --kv-min-tokens 128) trigger mx.max().item() synchronous Metal eval; fix: remove KV quantization flags
- Pattern 3: Metal Buffer Cache Limit — auto heuristic disables cache limit causing unbounded growth; fix: pass explicit --metal-cache-limit-gb 4
- Diagnostic workflow: check log for Prompt processing progress lines, test direct generation with fast=True, inspect server launch flags for KV quantization flags

## Concepts
- TurboQuant-MLX serving
- KV cache deadlock
- Metal buffer cache
- QJL correction kernel
- MLX

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md`

_Importance: 3 · Confidence: 1_
