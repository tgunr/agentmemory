---
type: file_write
title: Memory updated: Ollama/TQ independent operation logic reversed
description: /tq-stop now leaves Ollama running for SillyTavern roleplay; model switches tear down Ollama
resource: agentmemory://observation/obs_mta91hqv_2f3a4f01737d
tags: ["Ollama", "TurboQuant", "MLX", "モデル切り替え", "SillyTavern", "RAM management", "file_write"]
timestamp: 2026-08-26T15:29:05.811407+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 5
confidence: 1
---
# Summary

Updated persistent memory to reflect reversed logic: /tq-stop now preserves Ollama for SillyTavern roleplay while /tq08|/tq14|/tq27 model switches tear down Ollama to free RAM. This clarifies separation between Ollama infrastructure and TurboQuant model management.

## Facts
- Ollama serve (:11434) runs independently via net.polymicro.ollama.plist + Ollama.app, NOT com.turboquant.serve
- /tq-stop just unloads the TQ model from RAM and leaves Ollama UP (used for SillyTavern roleplay)
- Model switches /tq08|/tq14|/tq27 call tear_down_ollama() (pkill 'ollama serve' + Ollama.app binaries) to free Ollama's RAM for the TQ model
- tq_switch.sh path: /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
- Memory usage: 82% — 3,393/4,096 chars, 10 entries

## Concepts
- Ollama
- TurboQuant
- MLX
- モデル切り替え
- SillyTavern
- RAM management

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_
