---
type: CommandRun
title: Grep Hermes agent logs for MCP tool discovery and gateway events
description: Searched ~/.hermes/logs/agent.log.1 for MCP registration lines 11:07-11:10 and viewed log line ranges 16450-16470 and 16600-16630
resource: agentmemory://observation/obs_mxm9rchn_6f6a35cce58e
tags: ["MCP tool discovery", "Hermes gateway", "agent logs", "plugin registration", "MCP server registration", "shutdown sequence", "commandrun"]
timestamp: 2026-12-13T20:01:15.515816+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

A terminal command searched the Hermes agent log for MCP tool discovery messages and viewed specific log line ranges. The output confirmed 3386 tools from 8 MCP servers were registered, the Hermes Gateway started and shut down cleanly with platform adapters disconnecting, and a google provider plugin load failure occurred during startup.

## Facts
- MCP server 'BTT' (HTTP) registered 18 tools at 2026-12-13 11:05:44
- 3386 total tools registered from 8 MCP servers
- Providers registered: browser-use, default, deepinfra, fal, meta-ai, openrouter, nous image_gen providers
- Hermes Gateway started at 11:07:52, session storage at /Users/davec/.hermes/sessions
- Gateway shutdown completed at 11:08:26; telegram (3.37s), email, and local adapters disconnected
- SessionDB close done at +6.19s during shutdown phase
- Google provider plugin failed to load twice: ProviderProfile.__init__() got unexpected keyword argument 'forwards_m
- Nous auth keepalive warning: No access token found for Nous Portal login
- Task ID: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5

## Concepts
- MCP tool discovery
- Hermes gateway
- agent logs
- plugin registration
- MCP server registration
- shutdown sequence

## Files
- `~/.hermes/logs/agent.log.1`

_Importance: 4 · Confidence: 1_
