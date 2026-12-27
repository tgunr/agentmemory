---
type: file_edit
title: Added multi-model wiring reference to SKILL.md
description: References section expanded with multi-model serving doc entry
resource: agentmemory://observation/obs_mt9ukwxa_4e68953dac81
tags: ["multi-model serving", "tq_switch.sh mutual exclusion", "turboquant_mlx.serve flags", "live port verification pitfall", "file_edit"]
timestamp: 2026-08-26T08:44:17.707136+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

A patch operation appended a new bullet to the References section of turboquant-mlx-serving/SKILL.md, adding documentation for multi-model wiring alongside the existing tq-serve-flags.md reference. The new entry details running multiple model sizes concurrently on limited hardware, port management strategies, command wiring, and a key configuration pitfall.

## Facts
- Added `- references/multi-model-wiring.md` entry to References section in SKILL.md
- New reference covers running 14B/27B/8B models side by side on a 32 GB Mac
- Reference documents mutual-exclusion pair on :8000 via tq_switch.sh plus standalone :8008 model
- Reference documents provider + /tqNN quick-command wiring
- Reference documents "verify the LIVE port, config lies" pitfall
- Patch succeeded with success=true and no lint errors (.md files skipped)

## Concepts
- multi-model serving
- tq_switch.sh mutual exclusion
- turboquant_mlx.serve flags
- live port verification pitfall

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md`

_Importance: 5 · Confidence: 1_
