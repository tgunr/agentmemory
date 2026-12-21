---
type: FileRead
title: Read Hermes AI profile config: known toolsets and MCP servers
description: Lines 255-294 of 432 in the ai profile config.yaml
resource: agentmemory://observation/obs_mtaj6rvq_4631e5a5cd7e
tags: ["MCP servers", "Hermes profile configuration", "known_plugin_toolsets", "agentmemory", "context7 MCP", "desktop-commander", "basic-memory", "uvx / npx tool invocation", "fileread"]
timestamp: 2026-08-26T20:13:08.386795+00:00
source: agentmemory
session_id: 20260826_151050_b6b001
importance: 3
confidence: 1
---
# Summary

Partial read of the Hermes AI profile configuration revealing the known_plugin_toolsets block and six enabled MCP server definitions (agentmemory, comfyui, desktop-commander, git, basic-memory, context7). This documents the agent's tooling surface and local service endpoints, with the agentmemory secret env var redacted at capture time. Remaining config lines beyond 294 were not yet inspected.

## Facts
- File is /Users/davec/.hermes/profiles/ai/config.yaml (432 total lines, 12053 bytes); read offset=255 limit=40, result truncated.
- known_plugin_toolsets section ends with an entry for toolset "web"; under cli the only known plugin toolset is "spotify".
- mcp_servers entry "agentmemory": command /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs, enabled: true, env AGENTMEMORY_URL=http://localhost:3111 plus one redacted secret env var (AGENTMEMORY_[REDACTED_SECRET]).
- mcp_servers entry "comfyui": command /Users/davec/.hermes/node/bin/comfyui-mcp, enabled: true.
- mcp_servers entry "desktop-commander": command npx with args -y and @wonderwhy-er/desktop-commander, enabled: true.
- mcp_servers entry "git": command uvx with args --with mcp==1.2.0 --with mcp-server-git==0.5.0 mcp-server-git, enabled: true.
- mcp_servers entry "basic-memory": command /Users/davec/.local/bin/basic-memory with args ["mcp"], enabled: true.
- mcp_servers entry "context7": command npx with args -y and @upstash/context7-mcp@latest, enabled: true.
- Read was truncated; continuation hint suggests offset=295 for remaining lines.

## Concepts
- MCP servers
- Hermes profile configuration
- known_plugin_toolsets
- agentmemory
- context7 MCP
- desktop-commander
- basic-memory
- uvx / npx tool invocation
- YAML configuration

## Files
- `/Users/davec/.hermes/profiles/ai/config.yaml`

_Importance: 3 · Confidence: 1_
