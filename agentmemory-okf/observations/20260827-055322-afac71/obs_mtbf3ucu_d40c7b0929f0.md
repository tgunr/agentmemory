---
type: FileRead
title: Read SKILL.md for tq-serve-debug
description: Reviewing model switching and verification procedures
resource: agentmemory://observation/obs_mtbf3ucu_d40c7b0929f0
tags: ["mlops", "model switching", "memory residency", "RSS monitoring", "tq-serve-debug", "fileread"]
timestamp: 2026-08-27T11:06:39.339443+00:00
source: agentmemory
session_id: 20260827_055322_afac71
importance: 4
confidence: 1
---
# Summary

The user is reading the documentation for the tq-serve-debug skill to understand how to properly switch models and verify that weights are resident in memory. This is crucial to prevent the service from wedging under load due to memory pressure or swap usage.

## Facts
- Model switching requires deleting matching quick_commands aliases and models: entries in profiles.
- Freeing resident models (~8 GB) is done via `tq_switch.sh stop`.
- Verification steps include checking lsof for a single PID on port 8000 and checking RSS to ensure weights are resident.
- Successful recovery documentation is located in references/memory-pressure-recovery.md.

## Concepts
- mlops
- model switching
- memory residency
- RSS monitoring
- tq-serve-debug

## Files
- `/Users/davec/.hermes/skills/mlops/tq-serve-debug/SKILL.md`

_Importance: 4 · Confidence: 1_
