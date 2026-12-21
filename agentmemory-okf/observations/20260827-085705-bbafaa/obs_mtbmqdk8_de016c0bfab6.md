---
type: CommandRun
title: Configure Hermes model provider to ollama-launch
description: Set local Ollama base URL and 131k context length via hermes config
resource: agentmemory://observation/obs_mtbmqdk8_de016c0bfab6
tags: ["hermes config", "ollama-launch", "LLM provider configuration", "cron job provider snapshot", "commandrun"]
timestamp: 2026-08-27T14:40:07.974149+00:00
source: agentmemory
session_id: 20260827_085705_bbafaa
importance: 5
confidence: 1
---
# Summary

The terminal session reconfigured Hermes to use the ollama-launch LLM provider with a local base URL at port 11434 and a 131,072 token context length. A warning notes that 7 unpinned cron jobs have stored provider snapshots that mismatch the new global provider and will fail closed until explicitly pinned with hermes cron edit. The final config confirms qwen3:14b as the default model with ollama_num_ctx at 65536.

## Facts
- model.provider set to ollama-launch
- model.base_url set to http://127.0.0.1:11434/v1
- model.context_length set to 131072
- Configuration written to /Users/davec/.hermes/config.yaml
- Resulting model block: default qwen3:14b, provider ollama-launch, base_url http://127.0.0.1:11434/v1, context_length 131072, ollama_num_ctx 65536, api_key not-needed
- Warning: 7 enabled unpinned cron jobs have provider_snapshot values differing from the new global provider and will fail closed on next run

## Concepts
- hermes config
- ollama-launch
- LLM provider configuration
- cron job provider snapshot

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
