---
type: file_edit
title: Added Ollama RAM clarification note to turboquant model switch docs
description: Patched SKILL.md to explain stop vs model switch teardown behavior
resource: agentmemory://observation/obs_mta9asuv_657e42ee3d21
tags: ["model switching", "Ollama teardown", "RAM management", "file_edit"]
timestamp: 2026-08-26T15:36:20.114527+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 4
confidence: 1
---
# Summary

A patch added a clarifying note to the turboquant-model-switch skill documentation explaining that `tq_switch.sh stop` deliberately keeps Ollama running on port 11434 for SillyTavern roleplay while only unloading the TurboQuant model from RAM. The note specifies that the actual model switch commands (`/tq14`, `/tq8`, `/tq27`) are responsible for calling `tear_down_ollama()` to free Ollama's RAM, so any RAM retention after a switch indicates a missing teardown in the switch path rather than an issue with `stop`.

## Facts
- Patched file: /Users/davec/.hermes/skills/mlops/turboquant-model-switch/SKILL.md
- Added note: `stop` leaves Ollama running on :11434 for SillyTavern roleplay and only unloads the TurboQuant model from RAM
- Model switches (/tq14 /tq8 /tq27) call tear_down_ollama() to free Ollama RAM for incoming models
- If Ollama holds RAM after a switch, the switch path is missing the Ollama teardown — not `stop`
- Patch succeeded with lint skipped (no linter for .md files)

## Concepts
- model switching
- Ollama teardown
- RAM management

## Files
- `/Users/davec/.hermes/skills/mlops/turboquant-model-switch/SKILL.md`

_Importance: 4 · Confidence: 1_
