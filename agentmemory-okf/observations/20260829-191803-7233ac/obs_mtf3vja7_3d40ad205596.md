---
type: CommandRun
title: Checked enabled MCP servers in Hermes default profile
description: python3 YAML config inspection
resource: agentmemory://observation/obs_mtf3vja7_3d40ad205596
tags: ["MCP server configuration", "YAML config parsing", "Hermes profiles", "commandrun"]
timestamp: 2026-08-30T01:03:20.664736+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

A Python script inspected the Hermes default profile YAML to list enabled MCP servers. It found only context7 enabled, while canva and desktop-commander are disabled. This confirms the current MCP server activation state for the default profile.

## Facts
- Config path: /Users/davec/.hermes/profiles/default/config.yaml
- Only 'context7' MCP server is enabled in default profile
- 'canva' and 'desktop-commander' MCP servers are disabled
- Command exit code 0, no error

## Concepts
- MCP server configuration
- YAML config parsing
- Hermes profiles

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 4 · Confidence: 1_
