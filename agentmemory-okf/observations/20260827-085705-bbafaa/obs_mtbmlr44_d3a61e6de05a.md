---
type: decision
title: Retire TurboQuant, standardize on Ollama with qwen3:14b
description: User confirmed model server and default model selection via clarify tool
resource: agentmemory://observation/obs_mtbmlr44_d3a61e6de05a
tags: ["LLM server selection", "Ollama configuration", "qwen3 model sizing", "TurboQuant retirement", "decision"]
timestamp: 2026-08-27T14:36:32.255293+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 7
confidence: 1
---
# Summary

The user confirmed through the clarify tool that TurboQuant should be retired in favor of Ollama, and selected qwen3:14b as the default model despite higher memory usage, prioritizing answer quality over inference speed.

## Facts
- TurboQuant server will be retired; Ollama is confirmed as the single LLM server
- Default model selected: qwen3:14b (best answer quality, 7.9 tok/s, 15.2 GB RAM)
- Alternative qwen3:8b was faster at 12.5 tok/s with 10.8 GB RAM but not chosen
- Option to keep TurboQuant was offered and rejected

## Concepts
- LLM server selection
- Ollama configuration
- qwen3 model sizing
- TurboQuant retirement

_Importance: 7 · Confidence: 1_
