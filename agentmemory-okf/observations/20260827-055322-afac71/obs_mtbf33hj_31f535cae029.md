---
type: file_write
title: Document memory-pressure wedge recovery case study
description: Canonical instance of root cause #3 for 32GB Mac hardware
resource: agentmemory://observation/obs_mtbf33hj_31f535cae029
tags: ["memory-pressure wedge", "macOS swap usage", "process liveness signal", "prompt concurrency", "MLOps recovery", "file_write"]
timestamp: 2026-08-27T11:06:04.515720+00:00
source: agentmemory
session_id: 20260827_055322_afac71
importance: 7
confidence: 1
---
# Summary

The agent documented a specific failure mode where the ML server becomes non-responsive despite the health check passing, caused by extreme memory pressure and swap usage. This documentation provides the verified recovery procedure to prevent "re-wedging" via launchd KeepAlive.

## Facts
- Symptom: /health ok, but /v1/chat/completions times out at 60s.
- Diagnosis: Memory-pressure wedge where RAM is pinned against swap (vm_stat/sysctl showing near-zero free pages).
- Root Cause: Long context/stalled prompts blocking execution under --prompt-concurrency 1.
- Recovery Method: Kill process via lsof PID (not broken ps awk) and use tq_switch.sh to tear down both serve and idle Ollama RAM.
- Constraint: 27B models cannot fit alongside 14B models on this hardware configuration.

## Concepts
- memory-pressure wedge
- macOS swap usage
- process liveness signal
- prompt concurrency
- MLOps recovery

## Files
- `/Users/davec/.hermes/skills/mlops/tq-serve-debug/references/memory-pressure-recovery.md`

_Importance: 7 · Confidence: 1_
