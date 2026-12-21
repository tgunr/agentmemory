---
type: FileRead
title: Read worker config YAML
description: /Users/davec/.hermes/profiles/worker/config.yaml
resource: agentmemory://observation/obs_muqo0r4t_05d927af9038
tags: ["YAML configuration", "AI model provider config", "kilocode", "fileread"]
timestamp: 2026-10-02T07:52:26.715492+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 2
confidence: 1
---
# Summary

Read the worker configuration YAML file defining AI model provider settings for kilocode/kilo.ai. The file specifies model defaults, context lengths, API endpoints, and an environment-variable-backed API key. This is a routine configuration read with no modifications made.

## Facts
- Config file contains model settings with base_url https://api.kilo.ai/api/gateway
- Default model is kilo-auto/efficient with ollama_num_ctx 65536
- Provider kilocode uses API key from ${KILOCODE_API_KEY} environment variable
- Models kilo-auto/balanced and kilo-auto/efficient have context_length 1000000; kilo-auto/free has 256000
- discover_models is false; _config_version is 49
- File is 20 lines, 512 bytes, not truncated

## Concepts
- YAML configuration
- AI model provider config
- kilocode

## Files
- `/Users/davec/.hermes/profiles/worker/config.yaml`

_Importance: 2 · Confidence: 1_
