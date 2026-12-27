---
type: CommandRun
title: MCP server classification for airport route query
description: Ran classify.py via hermes_tools terminal with query about fastest airport route
resource: agentmemory://observation/obs_mu6yuc32_a3c0ba570d30
tags: ["MCP server classification", "autonomous AI agents", "config.yaml server enablement", "clasificación de servidores MCP", "commandrun"]
timestamp: 2026-09-18T12:59:59.529251+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 4
confidence: 1
---
# Summary

A Python script invoked classify.py through the hermes_tools terminal to classify a natural language query about airport routes. The classifier returned high confidence (0.80) suggesting two MCP servers (desktop-commander, macos-community) should be enabled in config.yaml, framed as a non-binding suggestion for the agent to apply.

## Facts
- Executed classify.py at ~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py with input "what is the fastest route to the airport"
- Output: Confidence 0.80, Suggested servers: desktop-commander, macos-community
- Output is a SUGGESTION only; accepting would set enabled: true for desktop-commander and macos-community, false for all other mcp_servers in config.yaml
- Execution took 12.39 seconds, 1 tool call made, kernel reused and remote
- Output captured: 278 bytes total, no truncation

## Concepts
- MCP server classification
- autonomous AI agents
- config.yaml server enablement
- clasificación de servidores MCP

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/classify.py`

_Importance: 4 · Confidence: 1_
