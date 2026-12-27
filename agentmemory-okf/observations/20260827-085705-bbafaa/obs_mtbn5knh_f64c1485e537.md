---
type: Error
title: Memory replace for local model topology failed
description: Attempt to record TurboQuant-MLX retirement and Ollama-only setup
resource: agentmemory://observation/obs_mtbn5knh_f64c1485e537
tags: ["TurboQuant-MLX retirement", "Ollama single local model server", "qwen3:14b", "launchd plist management", "model switch scripts", "config.yaml provider block", "memory replace API failure", "error"]
timestamp: 2026-08-27T14:51:57.002571+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 8
confidence: 1
---
# Summary

A memory replacement was issued to record that TurboQuant-MLX is retired and Ollama is the sole local model server. The call was rejected because the memory replace action required a content field, so the intended topology change was not applied. This matters because mixing the old TQ/Ollama switch behavior with the new Ollama-only setup would cause conflicting model-server lifecycle actions.

## Facts
- A memory replace call to update local model topology failed with error: content is required for 'replace' action.; success was false.
- The intended new state is that TurboQuant-MLX is retired as of 2026-08-27: both :8000 serves were killed, com.turboquant.serve.plist was moved aside to .disabled-<date>, the turboquant provider block was removed from global config.yaml, and /tqNN quick_commands were repurposed to ~/.hermes/scripts/ollama-switch.sh so they no longer tear Ollama down.
- Ollama is now the single local model server, defaulting to qwen3:14b via ollama-launch on port :11434, kept up by net.polymicro.ollama.plist; do not reintroduce TurboQuant unless asked.
- The replace old_text described older reversed logic: /tq08, /tq14, and /tq27 called tear_down_ollama() (pkill 'ollama serve' plus Ollama.app binaries) to free RAM for the TQ model because 27B would not fit alongside Ollama on 32GB; /tq-stop unloaded the TQ model and left Ollama up for SillyTavern roleplay; tq_switch.sh is at /Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh.
- Because the replace failed, the memory update is unconfirmed and the prior/old_text context should not be assumed superseded without verification.

## Concepts
- TurboQuant-MLX retirement
- Ollama single local model server
- qwen3:14b
- launchd plist management
- model switch scripts
- config.yaml provider block
- memory replace API failure

## Files
- `/Users/davec/MCP_Local/turboquant-mlx-work/tq_switch.sh`
- `~/.hermes/scripts/ollama-switch.sh`

_Importance: 8 · Confidence: 1_
