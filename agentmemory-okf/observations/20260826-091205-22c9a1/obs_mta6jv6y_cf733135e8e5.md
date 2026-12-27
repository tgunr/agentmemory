---
type: FileRead
title: Read Hermes config.yaml lines 121-163
description: /Users/davec/.hermes/profiles/default/config.yaml
resource: agentmemory://observation/obs_mta6jv6y_cf733135e8e5
tags: ["Hermes config", "YAML configuration", "model context length", "fallback model providers", "secret redaction", "fileread"]
timestamp: 2026-08-26T14:19:24.200098+00:00
source: agentmemory
session_id: 20260826_091205_22c9a1
importance: 3
confidence: 1
---
# Summary

Read the tail end of the Hermes YAML configuration file, revealing model context window settings, discovery toggle, config version, and commented-out blocks for security redaction/tirith scanning and fallback model provider failover with environment variable references.

## Facts
- context_length is set to 131072 (lines 121-122)
- discover_models is false (line 123)
- _config_version is 39 (line 124)
- agent is an empty object (line 125)
- Security section is commented out; redact_secrets and tirith pre-exec scanning are enabled by default
- Fallback model section lists supported providers: openrouter, openai-codex, nous, zai, kimi-coding, kimi-coding-cn, minimax, minimax-cn, bedrock
- File has 163 total lines, 5800 bytes

## Concepts
- Hermes config
- YAML configuration
- model context length
- fallback model providers
- secret redaction

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 3 · Confidence: 1_
