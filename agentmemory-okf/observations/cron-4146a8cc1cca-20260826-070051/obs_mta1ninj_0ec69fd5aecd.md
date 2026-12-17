---
type: discovery
title: Environment and Tool Configuration Discovery
description: Investigating himalaya and hermes mcp setups
resource: agentmemory://observation/obs_mta1ninj_0ec69fd5aecd
tags: ["MCP config", "himalaya", "hermes mcp", "LLM providers", "ollama", "discovery"]
timestamp: 2026-08-26T12:02:16.492925+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260826_070051
importance: 5
confidence: 1
---
# Summary

The agent performed a system inspection to locate configuration files for himalaya and hermes MCP. It successfully identified the binary paths, configuration file locations, and the specific LLM providers (Ollama, llama.cpp, Kilo Code, etc.) and model settings used by the environment.

## Facts
- himalaya binary is located at /opt/homebrew/bin/himalaya
- himalaya config is at ~/.config/himalaya/config.toml
- hermes mcp profiles include: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- hermes default model is tencent/hy3:free via nous provider
- ollama-launch provider is configured at http://127.0.0.1:11434/v1
- llama.cpp provider is configured at http://127.0.0.1:8081/v1 with 65536 context length

## Concepts
- MCP config
- himalaya
- hermes mcp
- LLM providers
- ollama

## Files
- `~/.config/himalaya/config.toml`
- `~/.hermes/config.yaml`
- `~/.hermes/profiles/`

_Importance: 5 · Confidence: 1_
