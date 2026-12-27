---
type: CommandRun
title: Inspected ~/.hermes/config.yaml MCP and tools sections
description: Terminal Python script read Hermes YAML config to check MCP and tool settings
resource: agentmemory://observation/obs_mxz2er3f_16c6f7afa16f
tags: ["MCP configuration", "tool_search", "YAML configuration", "Hermes agent config", "commandrun"]
timestamp: 2026-12-22T18:56:30.891354+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 2
confidence: 1
---
# Summary

A terminal command parsed ~/.hermes/config.yaml with PyYAML and printed the MCP and tools sections. The config has no MCP section configured, and its tools section only defines the auto-enabled tool_search with limits of 20/5 and a 10% threshold.

## Facts
- mcp section in ~/.hermes/config.yaml is null (not configured)
- tools section contains only one key: tool_search
- tool_search config: enabled "auto", max_search_limit 20, search_default_limit 5, threshold_pct 10
- Command exited 0 and was auto-approved via a previously saved 'always' approval for heredoc script execution

## Concepts
- MCP configuration
- tool_search
- YAML configuration
- Hermes agent config

## Files
- `~/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
