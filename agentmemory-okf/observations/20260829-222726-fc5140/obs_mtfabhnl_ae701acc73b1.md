---
type: CommandRun
title: Checked MCP server enabled states in Hermes config
description: Inspected /Users/davec/.hermes/profiles/default/config.yaml for enabled/disabled servers
resource: agentmemory://observation/obs_mtfabhnl_ae701acc73b1
tags: ["MCP server configuration", "YAML config parsing", "Hermes profiles", "commandrun"]
timestamp: 2026-08-30T04:03:42.750677+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 3
confidence: 1
---
# Summary

Ran a Python snippet to read the Hermes default profile config.yaml and determine which MCP servers are enabled. The result shows agentmemory and brave-search are enabled, while context7 is explicitly disabled. This verifies the current runtime-relevant server configuration state.

## Facts
- Config file path: /Users/davec/.hermes/profiles/default/config.yaml
- Currently enabled MCP servers: agentmemory, brave-search
- context7 enabled = False
- brave-search enabled = True
- Inspection performed via Python yaml parsing of the config file

## Concepts
- MCP server configuration
- YAML config parsing
- Hermes profiles

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 3 · Confidence: 1_
