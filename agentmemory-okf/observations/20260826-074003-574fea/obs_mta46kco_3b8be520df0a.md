---
type: FileRead
title: Read Hermes config.yaml provider section
description: Inspected lines 105-132 of default profile config
resource: agentmemory://observation/obs_mta46kco_3b8be520df0a
tags: ["Hermes config", "LLM provider configuration", "local inference", "fileread"]
timestamp: 2026-08-26T13:13:04.382838+00:00
source: agentmemory
session_id: 20260826_074003_574fea
importance: 2
confidence: 1
---
# Summary

Read the tail of the Hermes default profile config to inspect provider definitions. Two local providers are configured: llamacpp (port 8081) and turboquant (port 8080) with multiple Qwen3 models at varying context lengths.

## Facts
- File: /Users/davec/.hermes/profiles/default/config.yaml (3954 bytes, 132 lines)
- agentmemory_observer is enabled
- llamacpp provider: api http://127.0.0.1:8081/v1, default model llama3.2:3b, context_length 65536
- turboquant provider: api http://127.0.0.1:8080/v1, default model qwen3-14b-tq4, context lengths up to 262144
- config version 38, agent section empty

## Concepts
- Hermes config
- LLM provider configuration
- local inference

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 2 · Confidence: 1_
