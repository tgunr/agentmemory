---
type: discovery
title: Locate AgentMemory installation and configuration
description: Investigating local AgentMemory paths and Hermes configuration
resource: agentmemory://observation/obs_mxow16hi_ff60a1e21793
tags: ["MCP (Model Context Protocol)", "AgentMemory", "Hermes config", "local service discovery", "discovery"]
timestamp: 2026-12-15T16:00:18.198583+00:00
source: agentmemory
session_id: local-b5638df83c78941e7d4c4826bf561a957247b34442893dff4b2a7f7099da742e
importance: 5
confidence: 1
---
# Summary

The system searched for AgentMemory directories and checked the Hermes configuration file. This identifies the local installation path, the service URL, and confirms the presence of the agentmemory_observer tool.

## Facts
- AgentMemory directory exists at /Users/davec/.agentmemory
- AgentMemory binary/entry point is located at /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs
- AgentMemory runs on http://localhost:3111
- Hermes config (~/.hermes/config.yaml) contains agentmemory configuration and includes an agentmemory_observer tool

## Concepts
- MCP (Model Context Protocol)
- AgentMemory
- Hermes config
- local service discovery

## Files
- `/Users/davec/.agentmemory`
- `/Users/davec/MCP_Local/agentmemory/dist/standalone.mjs`
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
