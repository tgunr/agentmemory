---
type: CommandRun
title: Investigated enabled=None handling in Hermes MCP config
description: Terminal script checked config.yaml and mcp_config.py source
resource: agentmemory://observation/obs_mxz1ymnt_560d0e3acac5
tags: ["MCP server configuration", "enabled flag handling", "YAML config parsing", "Hermes agent config", "commandrun"]
timestamp: 2026-12-22T18:43:58.649113+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

Ran a Python snippet and grep to determine how enabled=None is interpreted in the Hermes MCP server configuration and where the active profile root lives. The output shows three MCP servers with enabled=None and source code confirming only boolean enabled values are recognized, implying None defaults to disabled. All top-level profile keys in config.yaml are None.

## Facts
- profile, profiles, and active_profile are all None in ~/.hermes/config.yaml
- MCP servers docmost, redmine, and zen have enabled=None; agentmemory, cloudflare, ollama-router have enabled=True; most others have enabled=False
- Source at hermes_cli/mcp_config.py:580 only treats enabled as active when isinstance(raw.get("enabled"), bool), so enabled=None is not treated as True
- Command was auto-approved by a previously saved 'always' approval rule for script execution via heredoc

## Concepts
- MCP server configuration
- enabled flag handling
- YAML config parsing
- Hermes agent config

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/hermes-agent/hermes_cli/mcp_config.py`

_Importance: 4 · Confidence: 1_
