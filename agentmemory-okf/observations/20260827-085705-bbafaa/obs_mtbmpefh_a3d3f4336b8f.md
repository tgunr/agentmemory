---
type: Error
title: Blocked edit to Hermes config removing TurboQuant provider
description: post_tool_call hook on patch tool
resource: agentmemory://observation/obs_mtbmpefh_a3d3f4336b8f
tags: ["Hermes config", "TurboQuant", "Ollama", "local model server", "security-sensitive configuration", "Hermes (設定)", "error"]
timestamp: 2026-08-27T14:39:22.443310+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

An attempt to patch the Hermes configuration file to remove the TurboQuant MLX provider block was blocked by a security policy prohibiting agents from modifying security-sensitive configuration files. The change would have retired TurboQuant in favor of Ollama as the sole local model server. The user must edit the file directly or use the Hermes CLI instead.

## Facts
- Patch attempted to replace the turboquant provider block in /Users/davec/.hermes/config.yaml with a comment noting TurboQuant was retired 2026-08-27
- The operation was refused: agent cannot modify security-sensitive Hermes configuration
- Ollama is intended to become the single local model server, with qwen3:14b kept as default
- User directed to edit ~/.hermes/config.yaml directly or use 'hermes config' instead
- The removed block configured TurboQuant (MLX coder) at http://127.0.0.1:8000/v1 with Qwen3 models (8B, 14B, 27B) and context lengths up to 262144

## Concepts
- Hermes config
- TurboQuant
- Ollama
- local model server
- security-sensitive configuration
- Hermes (設定)

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
