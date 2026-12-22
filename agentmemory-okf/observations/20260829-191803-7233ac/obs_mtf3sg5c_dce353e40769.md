---
type: Search
title: MCP server config sections found in Hermes profile YAML
description: Searched config.yaml for canva and desktop-commander entries
resource: agentmemory://observation/obs_mtf3sg5c_dce353e40769
tags: ["MCP server configuration", "Hermes profile config", "YAML configuration", "search"]
timestamp: 2026-08-30T01:00:56.636174+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

A file search was run against the Hermes profile config YAML to locate the canva and desktop-commander MCP server configuration blocks. The results confirm both servers are defined in the same file, with desktop-commander using npx to run @wonderwhy-er/desktop-commander and canva configured as an OAuth-protected remote MCP endpoint. This reveals how external MCP servers are provisioned in the user's agent environment.

## Facts
- Config file path: /Users/davec/.hermes/profiles/default/config.yaml
- desktop-commander section: command npx, args [-y, @wonderwhy-er/desktop-commander], tools.exclude present
- canva section: url https://mcp.canva.com/mcp, auth oauth
- Total matches: 26 across pattern search

## Concepts
- MCP server configuration
- Hermes profile config
- YAML configuration

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 5 · Confidence: 1_
