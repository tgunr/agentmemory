---
type: FileRead
title: Read Hermes profile config.yaml
description: /Users/davec/.hermes/profiles/default/config.yaml
resource: agentmemory://observation/obs_mta03xgv_4cfd70870ef8
tags: ["Hermes config", "YAML configuration", "MCP servers", "AgentMemory", "quick commands", "LLM providers", "fileread"]
timestamp: 2026-08-26T11:19:02.955623+00:00
source: agentmemory
session_id: 20260826_061434_4f74c0
importance: 4
confidence: 1
---
# Summary

The agent read the Hermes default profile configuration, revealing the local agent infrastructure including command aliases, memory settings, MCP server connections, and LLM provider endpoints. The AGENTMEMORY_SECRET was present in the file but is omitted here. This establishes the operational context for the Hermes agent environment.

## Facts
- Config defines quick_commands: route, classify, optimize, session-transfer, session-merge, session-move, project-list, project-stats, project-detect, action, am, llamacpp-swap, reset, suspend-mini, resume-mini, tq08, tq14, tq27, tq-stop
- Memory is enabled with provider agentmemory, flush_min_turns: 6, write_approval: false
- MCP servers configured: agentmemory (local standalone.mjs at localhost:3111) and cloudflare (oauth)
- Plugins: agentmemory_observer enabled
- Providers include llamacpp (llama3.2:3b, context_length 65536) and turboquant (truncated)
- External skills dir: ~/sources/hermes-knowledge/skills

## Concepts
- Hermes config
- YAML configuration
- MCP servers
- AgentMemory
- quick commands
- LLM providers

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 4 · Confidence: 1_
