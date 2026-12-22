---
type: CommandRun
title: Checked enabled MCP servers in Hermes default profile
description: Ran python3 to inspect /Users/davec/.hermes/profiles/default/config.yaml
resource: agentmemory://observation/obs_mtf3ttlo_87eca26c48c4
tags: ["MCP server configuration", "Hermes config", "YAML config", "commandrun"]
timestamp: 2026-08-30T01:02:00.727863+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 3
confidence: 1
---
# Summary

Ran a Python snippet via terminal to load the Hermes default profile YAML config and list enabled MCP servers. Only context7 is enabled; canva and desktop-commander are disabled. This confirms the current MCP server activation state for the default profile.

## Facts
- Config file: /Users/davec/.hermes/profiles/default/config.yaml
- DEFAULT profile enabled MCP servers: ['context7']
- canva enabled: False
- desktop-commander enabled: False
- context7 enabled: True

## Concepts
- MCP server configuration
- Hermes config
- YAML config

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 3 · Confidence: 1_
