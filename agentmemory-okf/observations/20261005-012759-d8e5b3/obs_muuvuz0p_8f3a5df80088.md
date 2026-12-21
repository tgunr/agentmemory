---
type: CommandRun
title: Hermes agent config, llamacpp port, and cache efficiency inspected
description: Python code executed via hermes_tools terminal to read YAML config, check port 8001, and query SQLite usage DB
resource: agentmemory://observation/obs_muuvuz0p_8f3a5df80088
tags: ["YAML configuration inspection", "provider base_url and API key settings", "TCP port listener check (lsof)", "SQLite token cache efficiency analysis", "llamacpp provider configuration", "commandrun"]
timestamp: 2026-10-05T06:42:58.630886+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 5
confidence: 1
---
# Summary

Executed a Python script through hermes_tools to inspect the Hermes agent configuration, verify the llamacpp provider is listening on port 8001, and analyze token cache efficiency from the local SQLite state database. The output confirms active provider settings, a running fm process on port 8001, and detailed per-model cache hit/write statistics for the last 30 days.

## Facts
- Config: max_turns=60, reasoning_effort=medium, service_tier=(empty), api_max_retries=3, disabled_toolsets=[], environment_probe=True
- Providers block keys: apple-fm, kilocode, llamacpp, ollama-launch
- llamacpp config: api=http://127.0.0.1:8081/v1, api_key=not-needed, context_length=65536, default_model=llama3.2:3b, discover_models=false
- Process "fm" (PID 27392) listening on TCP *:8001 (IPv6)
- Cache efficiency queried from ~/.hermes/state.db table session_model_usage for last 30 days, task='', calls>100
- Top cached model: kilo-auto/efficient with 4721 calls, 209,648,126 cache_read tokens, 7,968,358 cache_write tokens
- Config file path: /Users/davec/.hermes/config.yaml

## Concepts
- YAML configuration inspection
- provider base_url and API key settings
- TCP port listener check (lsof)
- SQLite token cache efficiency analysis
- llamacpp provider configuration

## Files
- `/Users/davec/.hermes/config.yaml`
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
