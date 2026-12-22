---
type: CommandRun
title: Live inference test against local Ollama gateway
description: Verified ai.hermes.gateway service, hermes config, and qwen3:14b completion
resource: agentmemory://observation/obs_mtbmyupi_3064d8143ae7
tags: ["launchd service management", "Ollama local LLM API", "hermes config resolution", "pipe to interpreter security risk", "commandrun"]
timestamp: 2026-08-27T14:46:43.438404+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

Confirmed the ai.hermes.gateway service (PID 7206) is active under launchd and that hermes config resolves to a local Ollama backend at 127.0.0.1:11434/v1 with qwen3:14b as the default model. A live chat completion was sent to verify end-to-end inference; the scanner flagged the curl-to-python3 pipe as HIGH but auto-approved it. The reply prefix appeared but the actual content was truncated in the captured output.

## Facts
- ai.hermes.gateway launchd service is running with PID 7206
- hermes config resolved: default model qwen3:14b, provider ollama-launch, base_url http://127.0.0.1:11434/v1
- Config shows context_length 131072, ollama_num_ctx 65536, api_key not-needed
- Executed non-streaming POST to http://127.0.0.1:11434/v1/chat/completions with model qwen3:14b
- Response piped through python3 JSON parse; output prefix "Ollama 14B reply:" printed, content truncated in capture
- Security scan flagged curl | python3 pipe as HIGH risk; command was auto-approved

## Concepts
- launchd service management
- Ollama local LLM API
- hermes config resolution
- pipe to interpreter security risk

_Importance: 5 · Confidence: 1_
