---
type: discovery
title: Search for fast-jev, context-engine, and OpenRouter integrations
description: Grep-based codebase discovery in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mv0t33tv_b61efb92cf4f
tags: ["fast-jev-compaction", "context-engine", "plugin registration", "MCP tool injection", "OpenRouter API", "discovery"]
timestamp: 2026-10-09T10:11:56.316958+00:00
source: agentmemory
session_id: 20261009_030534_37b4eb
importance: 5
confidence: 1
---
# Summary

The user performed a broad grep to map out the relationships between compaction algorithms (fast-jev), context engine tool injection, and plugin registration. This reveals how the agent manages context-related tools and external API integrations for decision making.

## Facts
- Found 'fast-jev-compaction' implementation in evals/compaction/jev_arm.py
- OpenRouter decisions URL is configured as https://openrouter.ai/api/alpha/decisions
- 'context_engine' is a specialized plugin component in hermes_cli/plugins.py
- mcp_tool_agent.py handles injection and routing for context-engine tools

## Concepts
- fast-jev-compaction
- context-engine
- plugin registration
- MCP tool injection
- OpenRouter API

## Files
- `~/.hermes/hermes-agent/evals/compaction/jev_arm.py`
- `~/.hermes/hermes-agent/tools/mcp_tool_agent.py`
- `~/.hermes/hermes-agent/hermes_cli/plugins.py`
- `~/.hermes/hermes-agent/evals/compaction/policies.py`

_Importance: 5 · Confidence: 1_
