---
type: decision
title: TurboQuant-MLX retired; Ollama sole local server
description: Memory add failed (4079/4096 chars) — consolidation required
resource: agentmemory://observation/obs_mtbn5cpf_ee359d5212a5
tags: ["local model serving", "Ollama", "TurboQuant retirement", "memory consolidation", "decision"]
timestamp: 2026-08-27T14:51:46.704858+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 8
confidence: 1
---
# Summary

TurboQuant-MLX was retired in favor of Ollama as the only local model server, with quick commands and config updated accordingly. The attempt to record this in memory failed due to the 4096-char limit, so overlapping/stale entries must be consolidated before retrying the add.

## Facts
- Both :8000 TQ serves killed; com.turboquant.serve.plist moved aside (.disabled-<date>)
- `turboquant` provider block removed from global config.yaml
- /tqNN quick_commands repurposed to call ~/.hermes/scripts/ollama-switch.sh; no longer tear Ollama down
- Ollama is now the single local model server, default qwen3:14b (ollama-launch @ :11434)
- Retirement reason: TQ unreliable (wedged-but-alive, ~8.8 tok/s vs Ollama 8B 12.5 / 14B 7.9) and user wants only one server
- Memory add rejected: 4079/4096 chars; new entry 563 chars would exceed limit; must consolidate via replace/remove then retry

## Concepts
- local model serving
- Ollama
- TurboQuant retirement
- memory consolidation

## Files
- `~/.hermes/config.yaml`
- `com.turboquant.serve.plist`
- `~/.hermes/scripts/ollama-switch.sh`

_Importance: 8 · Confidence: 1_
