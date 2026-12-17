---
type: Error
title: Failed to write SKILL.md for AgentMemory
description: Attempting to document AgentMemory MCP tools
resource: agentmemory://observation/obs_msaj4n1u_901cffeda53b
tags: ["MCP Tools", "AgentMemory", "memory crystallization", "knowledge graph", "error"]
timestamp: 2026-08-01T15:31:46.474656+00:00
source: agentmemory
session_id: 20260801_075936_c47c4c
importance: 5
confidence: 1
---
# Summary

The attempt to write the AgentMemory skill documentation failed because the underlying temporary file directory could not be located or created. This prevented the creation of the SKILL.md file containing AgentMemory tool definitions.

## Facts
- Target path: /root/.hermes/profiles/cc/skills/agentmemory/SKILL.md
- Error: /opt/homebrew/bin/bash: line 3: /root/.hermes/profiles/cc/skills/agentmemory/.hermes-tmp.93101: No such file or directory
- Content intended: Documentation for AgentMemory MCP tools (action management, knowledge graph, memory crystallization)

## Concepts
- MCP Tools
- AgentMemory
- memory crystallization
- knowledge graph

## Files
- `/root/.hermes/profiles/cc/skills/agentmemory/SKILL.md`

_Importance: 5 · Confidence: 1_
