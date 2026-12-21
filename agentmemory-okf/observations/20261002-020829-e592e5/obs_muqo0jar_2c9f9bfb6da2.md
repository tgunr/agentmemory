---
type: CommandRun
title: Hermes worker profile recreated and config inspected
description: Terminal deleted and recreated worker profile, then parsed config.yaml via Python
resource: agentmemory://observation/obs_muqo0jar_2c9f9bfb6da2
tags: ["Hermes CLI", "profile management", "YAML configuration", "LLM provider configuration", "commandrun"]
timestamp: 2026-10-02T07:52:16.561046+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 5
confidence: 1
---
# Summary

A terminal command removed and recreated the Hermes 'worker' profile, then used a Python one-liner to load profiles/worker/config.yaml. The fresh profile is configured for the kilocode provider via kilo.ai gateway but contains zero MCP servers and no API keys yet.

## Facts
- Deleted ~/.hermes/profiles/worker with hermes profile delete worker -y
- Created fresh worker profile with hermes profile create worker
- Config keys: _config_version, model, providers
- MCP servers count: 0
- Model config: provider kilocode, base_url https://api.kilo.ai/api/gateway, default kilo-auto/efficient, ollama_num_ctx 65536
- Fresh profile has no API keys yet; will inherit from shell environment

## Concepts
- Hermes CLI
- profile management
- YAML configuration
- LLM provider configuration

## Files
- `~/.hermes/profiles/worker/config.yaml`
- `~/.hermes/profiles/worker/SOUL.md`

_Importance: 5 · Confidence: 1_
