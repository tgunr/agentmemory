---
type: file_edit
title: Corrected SKILL.md pitfall on Ollama lifecycle during /tq-stop
description: Documentation fix clarifying that Ollama staying up after /tq-stop is intentional
resource: agentmemory://observation/obs_mta9an5z_d961ab3d0a58
tags: ["TurboQuant MLX serving", "Ollama lifecycle management", "tq_switch.sh stop vs switch cases", "tear_down_ollama", "SillyTavern roleplay", "file_edit"]
timestamp: 2026-08-26T15:36:12.739028+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 5
confidence: 1
---
# Summary

A patch updated a Pitfalls entry in the TurboQuant MLX serving skill to correct the documented behavior around Ollama and /tq-stop. The change prevents future maintainers from adding an Ollama kill to the stop case, which would break roleplay, and directs debugging toward the switch path when RAM usage persists after a model switch.

## Facts
- The pitfall entry was rewritten in /Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md: Ollama survives /tq-stop ON PURPOSE because the stop case only unloads the TurboQuant model and restores the cloud model, while Ollama on :11434 has a separate lifecycle (§6) left up for SillyTavern roleplay.
- The model switches /tq14, /tq8, and /tq27 call tear_down_ollama() to free Ollama's RAM for the incoming TurboQuant model, since a 32 GB Mac cannot hold both Ollama and the 27B.
- If a user reports Ollama still using RAM after switching to /tq14, the bug is tear_down_ollama missing from the switch path, not from stop; the function currently sits right after the shared tear_down.
- The old text incorrectly implied /tq-stop should call tear_down_ollama and warned against moving that kill into the shared tear_down used by switch cases; that guidance was reversed.

## Concepts
- TurboQuant MLX serving
- Ollama lifecycle management
- tq_switch.sh stop vs switch cases
- tear_down_ollama
- SillyTavern roleplay

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-mlx-serving/SKILL.md`

_Importance: 5 · Confidence: 1_
