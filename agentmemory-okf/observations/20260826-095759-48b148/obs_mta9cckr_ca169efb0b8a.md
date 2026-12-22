---
type: Observation
title: Memory updated with OLLAMA/TQ resource logic
description: memory.add replace operation clarifying reversed Ollama teardown behavior
resource: agentmemory://observation/obs_mta9cckr_ca169efb0b8a
tags: ["Ollama", "TQ model switching", "RAM management", "tear_down_ollama", "SillyTavern", "observation"]
timestamp: 2026-08-26T15:37:32.326560+00:00
source: agentmemory
session_id: 20260826_095759_48b148
importance: 5
confidence: 1
---
# Summary

The memory entry was updated to clarify the reversed resource management logic between Ollama and the TQ model. The /tq08|/tq14|/tq27 switches now tear down Ollama to free RAM for the 27B TQ model, while /tq-stop only unloads the TQ model and keeps Ollama running for SillyTavern roleplay.

## Facts
- OLLAMA runs independently via net.polymicro.ollama.plist + Ollama.app on port 11434, not com.turboquant.serve
- /tq08|/tq14|/tq27 call tear_down_ollama() (pkill 'ollama serve' + Ollama.app binaries) to free RAM for the TQ model
- 27B TQ model won't fit alongside Ollama on 32GB RAM
- /tq-stop just unloads the TQ model from RAM and leaves Ollama UP for SillyTavern roleplay
- tq_switch.sh path: /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh
- Memory usage: 83% (3,427/4,096 chars), 10 entries

## Concepts
- Ollama
- TQ model switching
- RAM management
- tear_down_ollama
- SillyTavern

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 5 · Confidence: 1_
