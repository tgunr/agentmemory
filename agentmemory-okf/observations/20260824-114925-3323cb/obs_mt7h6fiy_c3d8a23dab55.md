---
type: discovery
title: Desktop Commander get_config tool schema retrieved
description: tool_describe called on mcp__desktop_commander__get_config
resource: agentmemory://observation/obs_mt7h6fiy_c3d8a23dab55
tags: ["MCP tool schema introspection", "Desktop Commander configuration", "discovery"]
timestamp: 2026-08-24T16:53:34.615757+00:00
source: agentmemory
session_id: 20260824_114925_3323cb
importance: 3
confidence: 1
---
# Summary

The agent introspected the mcp__desktop_commander__get_config tool via tool_describe to learn its schema. The tool exposes full server configuration including security, limits, telemetry, client history, version, and system info, supporting an optional origin parameter. This informs how the agent can query and use Desktop Commander capabilities.

## Facts
- mcp__desktop_commander__get_config returns the complete Desktop Commander server configuration as JSON
- Config fields: blockedCommands, defaultShell, allowedDirectories, fileReadLineLimit (default 1000), fileWriteLineLimit (default 50), telemetryEnabled, currentClient, clientHistory, version, systemInfo
- Accepts an optional "origin" parameter with enum values "ui" or "llm"
- Tool can be referenced in instructions as "DC: ..." or "use Desktop Commander to ..."

## Concepts
- MCP tool schema introspection
- Desktop Commander configuration

_Importance: 3 · Confidence: 1_
