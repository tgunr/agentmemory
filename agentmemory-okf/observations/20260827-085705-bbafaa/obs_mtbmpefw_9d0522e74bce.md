---
type: Error
title: Hermes config patch blocked for security reasons
description: post_tool_call hook after failed patch to ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mtbmpefw_9d0522e74bce
tags: ["Ollama model switching", "Hermes config", "TurboQuant retirement", "error"]
timestamp: 2026-08-27T14:39:22.458956+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

The agent attempted to patch Hermes config to retire the old TurboQuant tq_switch.sh model-switching scripts and replace them with direct Ollama HTTP API calls that load qwen3 models into RAM without restarting Ollama. The write was refused because ~/.hermes/config.yaml is security-sensitive, so the config change was not applied.

## Facts
- Target file: /Users/davec/.hermes/config.yaml
- Patch replaced tq_switch.sh script calls with direct Ollama API curl commands to 127.0.0.1:11434
- Models referenced: qwen3:14b, qwen3:latest-128k, qwen3.6:27b-mlx
- Reason: TurboQuant retired 2026-08-27; Ollama is now the single persistent server
- Error message: Refusing to write to Hermes config file; agent cannot modify security-sensitive configuration
- Suggested alternatives: edit ~/.hermes/config.yaml directly or use 'hermes config'

## Concepts
- Ollama model switching
- Hermes config
- TurboQuant retirement

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
