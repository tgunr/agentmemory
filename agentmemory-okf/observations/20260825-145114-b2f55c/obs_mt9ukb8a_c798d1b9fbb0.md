---
type: file_write
title: Multi-model TurboQuant wiring documentation written
description: skill_manage write_file for turboquant-mlx-serving skill
resource: agentmemory://observation/obs_mt9ukb8a_c798d1b9fbb0
tags: ["multi-model serving", "MLX", "TurboQuant", "mutual exclusion", "port allocation", "memory-constrained inference", "provider configuration", "file_write"]
timestamp: 2026-08-26T08:43:49.591526+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

A documentation file was written describing how to run multiple TurboQuant MLX models side by side on a 32 GB Mac without exhausting unified memory. It defines a mutual-exclusion pattern where 14B and 27B share port :8000 via tq_switch.sh, while the 8B model runs standalone on :8008 via tq08.sh. The doc also covers Hermes provider configuration, start/stop quick commands, live-port verification, and the convert_streaming CLI pitfall.

## Facts
- File references/multi-model-wiring.md written to skill turboquant-mlx-serving
- Full path: /Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/references/multi-model-wiring.md
- Pattern: 14B and 27B models are mutually exclusive on port :8000, flipped by tq_switch.sh 14|27
- 8B model runs standalone on port :8008 via tq08.sh (start|stop|status), not part of tq_switch.sh
- Memory constraint: 32 GB Mac cannot hold 14B + 27B + 8B resident at once (~30 GB total)
- Hermes wiring includes turboquant8 provider block and quick_commands tq08 / tq08-stop
- Live port is authoritative over config port; probe ports 8000/8008/8080/8083 to verify
- Gotcha: convert_streaming has no CLI; --streaming flag lives on convert command

## Concepts
- multi-model serving
- MLX
- TurboQuant
- mutual exclusion
- port allocation
- memory-constrained inference
- provider configuration

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/references/multi-model-wiring.md`

_Importance: 5 · Confidence: 1_
