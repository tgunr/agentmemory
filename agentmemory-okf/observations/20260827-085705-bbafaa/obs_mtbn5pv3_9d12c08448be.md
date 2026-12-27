---
type: Observation
title: Retire TurboQuant-MLX; Ollama becomes sole local model server
description: Memory entry updated to record local model server architecture as of 2026-08-27
resource: agentmemory://observation/obs_mtbn5pv3_9d12c08448be
tags: ["local model server", "Ollama", "TurboQuant-MLX", "launchd plist", "model provider configuration", "quick command repurposing", "observation"]
timestamp: 2026-08-27T14:52:03.757763+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 9
confidence: 1
---
# Summary

The memory entry was replaced with a new local model architecture: TurboQuant-MLX is retired and its services/configuration are disabled. Ollama now handles all local inference by default, with launchd supervision and the quick commands repurposed to switch Ollama models without stopping Ollama.

## Facts
- TurboQuant-MLX is retired as of 2026-08-27; both :8000 TurboQuant serve processes were killed.
- com.turboquant.serve.plist was moved aside with a .disabled-<date> suffix, and the turboquant provider block was removed from the global config.yaml.
- /tqNN quick_commands were repurposed to ~/.hermes/scripts/ollama-switch.sh and no longer tear down Ollama.
- Ollama is now the single local model server, defaulting to qwen3:14b on port :11434 via ollama-launch, kept up by net.polymicro.ollama.plist.
- Do not re-introduce TurboQuant unless explicitly asked.

## Concepts
- local model server
- Ollama
- TurboQuant-MLX
- launchd plist
- model provider configuration
- quick command repurposing

## Files
- `~/.hermes/scripts/ollama-switch.sh`

_Importance: 9 · Confidence: 1_
