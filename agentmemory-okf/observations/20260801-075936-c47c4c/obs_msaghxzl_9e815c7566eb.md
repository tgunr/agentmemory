---
type: FileRead
title: Read Hermes config.yaml for cc profile
description: Inspected model/provider and agent settings in /Users/davec/.hermes/profiles/cc/config.yaml
resource: agentmemory://observation/obs_msaghxzl_9e815c7566eb
tags: ["Hermes configuration", "Ollama provider", "Apple Foundation Models", "model gateway", "agent runtime settings", "fileread"]
timestamp: 2026-08-01T14:18:08.320741+00:00
source: agentmemory
session_id: 20260801_075936_c47c4c
importance: 3
confidence: 1
---
# Summary

A routine read of the cc profile's Hermes configuration revealed a multi-provider setup routing default traffic through the Kilo gateway while offering local Ollama and Apple Foundation Models as alternatives. This establishes the runtime's model defaults, available local models, and agent behavior limits, which are useful context for subsequent tool and model selection.

## Facts
- Main model config: provider kilo, base_url https://api.kilo.ai/api/gateway, default model kilo-auto/efficient, ollama_num_ctx 65536.
- Provider ollama-launch uses local API http://127.0.0.1:11434/v1 with default model qwen2.5-coder:14b and a large model list (e.g. qwen3.6:35b-a3b, ornith:9b, qwen3-coder:latest, deepseek-coder-v2:16b-lite-base-q8_0, gemma3:12b, llava:latest).
- Provider apple-fm uses local API http://localhost:8001/v1 with api_key "not-needed", discover_models true, default_model system, and model system.
- fallback_providers is empty; toolsets include hermes-cli and web.
- Agent settings: max_turns 150, gateway_timeout 1800, restart_drain_timeout 180, api_max_retries 3, gateway_timeout_warning 900, clarify_timeout 600, gateway_notify_interval 180, gateway_auto_continue_freshness 3600, tool_use_enforcement auto, task_completion_guidance true, parallel_tool_call_guidance true.
- File content was truncated after agent.image_input_mode.

## Concepts
- Hermes configuration
- Ollama provider
- Apple Foundation Models
- model gateway
- agent runtime settings

## Files
- `/Users/davec/.hermes/profiles/cc/config.yaml`

_Importance: 3 · Confidence: 1_
