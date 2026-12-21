---
type: file_write
title: Wrote opencode config validator script to skill
description: skill_manage wrote validate-opencode-config.js to opencode-config skill
resource: agentmemory://observation/obs_mrtmo1k1_cc6760f6a2e3
tags: ["JSONC parsing", "JSON Schema $defs validation", "opencode MCP server configuration", "opencode-config", "file_write"]
timestamp: 2026-07-20T19:38:45.599037+00:00
source: agentmemory
session_id: 20260720_141942_a3ced1
importance: 5
confidence: 1
---
# Summary

A JavaScript validator script was written to the opencode-config skill. The script fetches the official opencode schema, parses the user's JSONC config (stripping line comments safely), and validates each MCP server entry against the corresponding $defs schema definition, exiting non-zero on any violations.

## Facts
- Action: write_file via skill_manage tool
- Skill name: opencode-config
- File path: scripts/validate-opencode-config.js
- Full output path: /Users/davec/.hermes/skills/config/opencode-config/scripts/validate-opencode-config.js
- Script validates ~/.config/opencode/opencode.jsonc against https://opencode.ai/config.json schema
- Script checks each mcp server against matching $defs config (McpLocalConfig, McpRemoteConfig, McpOAuthConfig)
- Operation succeeded: File written successfully

## Concepts
- JSONC parsing
- JSON Schema $defs validation
- opencode MCP server configuration
- opencode-config

## Files
- `/Users/davec/.hermes/skills/config/opencode-config/scripts/validate-opencode-config.js`

_Importance: 5 · Confidence: 1_
