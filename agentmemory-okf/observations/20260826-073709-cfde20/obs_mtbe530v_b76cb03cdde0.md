---
type: FileRead
title: Read Hermes Default Config
description: /Users/davec/.hermes/profiles/default/config.yaml
resource: agentmemory://observation/obs_mtbe530v_b76cb03cdde0
tags: ["quick commands", "MCP servers", "AgentMemory", "llamacpp", "turboquant", "fileread"]
timestamp: 2026-08-27T10:39:37.041106+00:00
source: agentmemory
session_id: 20260826_073709_cfde20
importance: 5
confidence: 1
---
# Summary

The user inspected the primary Hermes configuration file to understand available quick commands, MCP server integrations, and configured LLM providers. This provides a roadmap for available automation scripts and local model endpoints.

## Facts
- Defines quick_commands including route, classify, optimize, session-transfer, and session-merge.
- Includes 'am' command for querying AgentMemory (search, status, remember, recall, grep).
- Configures MCP servers: agentmemory (local) and cloudflare.
- Configures LLM providers: llama.cpp (local llama3.2:3b) and turboquant (local qwen3-14b-tq4).
- Memory settings: enabled, user_profile_enabled: true, provider: agentmemory.

## Concepts
- quick commands
- MCP servers
- AgentMemory
- llamacpp
- turboquant

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 5 · Confidence: 1_
