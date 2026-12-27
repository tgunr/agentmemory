---
type: FileRead
title: Read Hermes memory notes on MCP Router retirement and model configs
description: Read lines 8-13 of /Users/davec/.hermes/memories/MEMORY.md (file has 18 lines total; 3618 bytes)
resource: agentmemory://observation/obs_mt957aeu_9fc1e0a8d197
tags: ["Hermes agent configuration", "MCP server configuration", "Qwen3-14B-TQ4", "Qwen3.8-27B-tq4-g64", "TurboQuant MLX quantization", "context_length / max_position_embeddings", "YaRN scaling", "Ollama provider", "fileread"]
timestamp: 2026-08-25T20:53:51.604037+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 7
confidence: 1
---
# Summary

Reading the Hermes memory file revealed that the old MCP Router approach is retired and that model context requirements exceed 65K, driving a switch from Qwen2.5-Coder-14B to Qwen3-14B-TQ4. The notes also document the 27B model's config quirks and the turboquant provider setup. This matters because patching or debugging without confirming the active model/process path can waste effort.

## Facts
- MCP Router is RETIRED — do not reference it; MCP servers are now defined directly in Hermes config.yaml, with per-profile configs under ~/.hermes/profiles/<name>/.
- Hermes needs LLM context greater than 65K; /tq14 (14B) was wired to Qwen2.5-Coder-14B, whose 32K hard cap fails that gate.
- Replacement for /tq14 is Qwen/Qwen3-14B-TQ4: 128K native context, YaRN factor 4.0, non-gated Apache 2.0, convert with --streaming on 32GB.
- /tq27 is Qwen3.8-27B-tq4-g64 with a 256K true window; TurboQuant serve_vlm underreports 32768, so set context_length 262144.
- Both models live in profiles/ollama/config.yaml under the turboquant provider (:8080 = 14B, :8083 = 27B via LaunchAgent); switch script tq_switch.sh is at MCP_Local/turboquant-mlx-work/.
- Verify max_position_embeddings > 65K before relying on a model for Hermes.
- Feedback dated 2026-08-22: when debugging a live system, confirm the running process actually uses the code path being patched (restart if needed) before editing multiple files.

## Concepts
- Hermes agent configuration
- MCP server configuration
- Qwen3-14B-TQ4
- Qwen3.8-27B-tq4-g64
- TurboQuant MLX quantization
- context_length / max_position_embeddings
- YaRN scaling
- Ollama provider
- LaunchAgent service management

## Files
- `/Users/davec/.hermes/memories/MEMORY.md`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`
- `MCP_Local/turboquant-mlx-work/tq_switch.sh`

_Importance: 7 · Confidence: 1_
