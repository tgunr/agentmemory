---
type: CommandRun
title: Inspect hermes config platforms and MCP settings
description: Diagnostic check of ~/.hermes config via load_config()
resource: agentmemory://observation/obs_mxmaagrm_322418e29572
tags: ["hermes config", "MCP lazy loading", "platform configuration", "commandrun"]
timestamp: 2026-12-13T20:16:07.522782+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 3
confidence: 1
---
# Summary

Ran a diagnostic Python snippet against hermes_cli.config.load_config() to inspect platform and MCP configuration. Results show only telegram is configured as a platform, 8 MCP servers are lazy, and discord settings live at top-level rather than under platforms or platform_toolsets.

## Facts
- Configured platforms list contains only 'telegram'
- 8 MCP servers have lazy loading enabled
- No platform_toolsets entries for google_chat, teams, or discord
- Discord configuration exists at top-level key 'discord', not under platforms

## Concepts
- hermes config
- MCP lazy loading
- platform configuration

## Files
- `~/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
