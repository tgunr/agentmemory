---
type: discovery
title: Inspect Hermes configuration file
description: Reading ~/.hermes/config.yaml to understand system capabilities and fallback settings
resource: agentmemory://observation/obs_mtk4qx5a_edbe1f9db923
tags: ["configuration management", "model failover", "LLM provider orchestration", "YAML configuration", "discovery"]
timestamp: 2026-09-02T13:26:35.849420+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 4
confidence: 1
---
# Summary

The user executed a Python snippet to tail the last 40 lines of the Hermes configuration file. This reveals the currently active tool modules and the documentation for the model fallback architecture.

## Facts
- The configuration file exists at ~/.hermes/config.yaml
- Enabled capabilities include image_gen, memory, session_search, skills, spotify, stt, terminal, todo, tts, video, video_gen, vision, web, x_search, and yuanbao
- The system supports an automatic provider failover mechanism (fallback_model)
- Supported fallback providers include openrouter, openai-codex, nous, zai, kimi-coding, minimax, and bedrock

## Concepts
- configuration management
- model failover
- LLM provider orchestration
- YAML configuration

## Files
- `~/.hermes/config.yaml`

_Importance: 4 · Confidence: 1_
