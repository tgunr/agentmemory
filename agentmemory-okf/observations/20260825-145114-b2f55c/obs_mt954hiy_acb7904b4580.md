---
type: CommandRun
title: Inspected Ollama config and TurboQuant conversion progress
description: Ran Python YAML check and tail of conversion log in turboquant-mlx-work
resource: agentmemory://observation/obs_mt954hiy_acb7904b4580
tags: ["YAML config inspection", "TurboQuant 4-bit quantization", "huggingface_hub IncompleteSnapshotError", "Qwen3-8B model conversion", "commandrun"]
timestamp: 2026-08-25T20:51:40.855586+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 5
confidence: 1
---
# Summary

Validated the Ollama profile YAML and checked TurboQuant conversion logs. Despite an initial incomplete snapshot error for Qwen/Qwen3-8B due to disabled outgoing traffic, the 4-bit quantization completed successfully, producing model.safetensors, config.json, and chat_template.jinja in the qwen3-8b-tq4 output directory.

## Facts
- YAML config at /Users/davec/.hermes/profiles/ollama/config.yaml is valid
- Providers listed: apple-fm, llamacpp, macmlx, rapidmlx, turboquant, turboquant8
- Quick commands containing 'tq': tq14, tq27, tq08, tq08-stop
- Conversion log initially showed huggingface_hub.errors.IncompleteSnapshotError for Qwen/Qwen3-8B revision main; 3 files missing (.gitattributes, LICENSE, README.md) due to local_files_only=True
- Conversion ultimately succeeded: Streaming TurboQuant convert 4-bit gs=64 arch=qwen3 shard=5 GB
- Quantized 253 Linear layers + 0 SwitchLinear layers in 39.1s (4.91 GB across 1 shard)
- Output directory /Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4 contains chat_template.jinja, config.json, model.safetensors

## Concepts
- YAML config inspection
- TurboQuant 4-bit quantization
- huggingface_hub IncompleteSnapshotError
- Qwen3-8B model conversion

## Files
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `/Users/davec/Library/Logs/tq8-convert.log`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4/model.safetensors`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4/config.json`
- `/Users/davec/MCP_Local/turboquant-mlx-work/qwen3-8b-tq4/chat_template.jinja`

_Importance: 5 · Confidence: 1_
