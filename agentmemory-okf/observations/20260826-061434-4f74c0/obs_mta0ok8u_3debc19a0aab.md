---
type: FileRead
title: Read Hermes config commands section (lines 660-673)
description: Partial read of /Users/davec/.hermes/config.yaml revealing exec-type command entries
resource: agentmemory://observation/obs_mta0ok8u_3debc19a0aab
tags: ["Hermes config.yaml", "exec-type slash commands", "llama.cpp model swap", "TurboQuant MLX", "AgentMemory local instance", "session reset", "YAML command definitions", "fileread"]
timestamp: 2026-08-26T11:35:05.595551+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 4
confidence: 1
---
# Summary

This read inspected the command/slash-command definition block of the Hermes agent config, which maps named commands to shell scripts or CLI invocations of type exec. It reveals existing tooling for swapping local llama.cpp models, switching TurboQuant MLX work variants (14 and 27), resetting the Hermes session, and querying a local AgentMemory instance. Useful for understanding how new commands should be registered in the same YAML structure.

## Facts
- File: /Users/davec/.hermes/config.yaml, total 1131 lines, 26931 bytes
- Read window was offset 660, limit 14 (lines 660-673); output flagged truncated, next offset 674
- Line 660-661: a command entry (name above read window) described as "Search/query the local AgentMemory instance", type: exec
- llamacpp-swap: command `bash ~/.hermes/scripts/swap-llamacpp-model.sh`, type: exec
- tq14: type exec, command `bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 14`
- tq27: type exec, command `bash /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh 27`
- reset: command `hermes session reset`, type: exec
- Config entries are YAML mappings with `command` and `type` keys; several entries put `type: exec` before `command`

## Concepts
- Hermes config.yaml
- exec-type slash commands
- llama.cpp model swap
- TurboQuant MLX
- AgentMemory local instance
- session reset
- YAML command definitions

## Files
- `/Users/davec/.hermes/config.yaml`
- `~/.hermes/scripts/swap-llamacpp-model.sh`
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 4 · Confidence: 1_
