---
type: CommandRun
title: Hermes agent status check via SSH
description: Remote status query on pve.local after 30s delay
resource: agentmemory://observation/obs_mtkavtfo_aff8099430f4
tags: ["Hermes agent", "llamacpp provider", "GGUF model", "SSH remote execution", "hermes status", "commandrun"]
timestamp: 2026-09-02T16:18:22.018237+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

An SSH command was executed against pve.local to check the Hermes agent status following a 30-second sleep. The agent is installed but currently stopped, backed by a custom llamacpp provider serving a Qwen2.5 7B instruct GGUF model. The query succeeded with exit code 0.

## Facts
- Host: pve.local
- Command: ssh pve.local 'sleep 30; ~/.hermes/hermes-agent/venv/bin/hermes status'
- Model: /home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf
- Provider: custom:llamacpp
- Status: ✗ stopped
- Service: installed but stopped
- Exit code: 0, no error

## Concepts
- Hermes agent
- llamacpp provider
- GGUF model
- SSH remote execution
- hermes status

## Files
- `/home/davec/models/qwen2.5-7b-instruct-q4_k_m-00001-of-00002.gguf`
- `~/.hermes/hermes-agent/venv/bin/hermes`

_Importance: 4 · Confidence: 1_
