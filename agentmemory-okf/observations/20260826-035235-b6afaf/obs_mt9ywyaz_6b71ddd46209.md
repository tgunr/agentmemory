---
type: FileRead
title: Read Hermes Ollama config.yaml command definitions
description: Lines 595-614 of 1006-line config file showing exec command definitions
resource: agentmemory://observation/obs_mt9ywyaz_6b71ddd46209
tags: ["Hermes Ollama config YAML", "exec command definitions", "model switching scripts", "turboquant mlx", "ollama", "fileread"]
timestamp: 2026-08-26T10:45:37.832995+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

Read a section of the Hermes Ollama configuration YAML file showing command definitions for model management scripts including llama.cpp swapping and TurboQuant MLX model switching. The read was truncated at line 614, with more config remaining. This reveals how the local agent memory and model switching are wired into the Hermes profile.

## Facts
- File path: /Users/davec/.hermes/profiles/ollama/config.yaml
- Total lines: 1006, file size: 24836 bytes, truncated read
- Contains llamacpp-swap exec command using ~/.hermes/scripts/swap-llamacpp-model.sh
- Contains tq14, tq27, tq08 exec commands using tq_switch.sh with parameters 14, 27, 8
- Contains tq08-stop exec command using tq_switch.sh stop
- Contains reset command definition starting at line 614
- Script directories: ~/.hermes/scripts/ and /Users/davec/MCP_Local/turboquant-mlx-work/

## Concepts
- Hermes Ollama config YAML
- exec command definitions
- model switching scripts
- turboquant mlx
- ollama

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 3 · Confidence: 1_
