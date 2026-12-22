---
type: FileRead
title: Read Hermes config.yaml provider section
description: Lines 150-194 of /Users/davec/.hermes/config.yaml
resource: agentmemory://observation/obs_muny0ifz_16561c6cb13e
tags: ["YAML configuration", "LLM provider configuration", "Hermes config", "fileread"]
timestamp: 2026-09-30T10:08:53.084673+00:00
source: agentmemory
session_id: 20260930_044653_66ee9d
importance: 3
confidence: 1
---
# Summary

Read lines 150-194 of the Hermes configuration YAML, revealing provider definitions for Apple FM, llamacpp (local), and kilocode (remote), plus fallback providers and initial toolsets. The file is 1241 lines long and was truncated, indicating more configuration remains beyond line 194.

## Facts
- File path: /Users/davec/.hermes/config.yaml, total_lines: 1241, file_size: 30635, truncated at offset 150
- Apple FM provider configured with default_model: system, discover_models: true
- llamacpp provider API: http://127.0.0.1:8081/v1, default_model: llama3.2:3b, discover_models: false
- llamacpp models: llama3.2:3b, qwen3:14b, qwen3-coder:18b, deepseek-coder-v2:16b, devstral:latest, all context_length: 65536
- kilocode provider API: https://api.kilo.ai/api/gateway, api_key: ${KILOCODE_API_KEY}, default_model: kilo-auto/efficient
- fallback_providers: kilocode with models poolside/laguna-s-2.1:free and stepfun/step-3.7-flash:free
- toolsets configured: hermes-cli, web; agent key present but empty at line 194

## Concepts
- YAML configuration
- LLM provider configuration
- Hermes config

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
