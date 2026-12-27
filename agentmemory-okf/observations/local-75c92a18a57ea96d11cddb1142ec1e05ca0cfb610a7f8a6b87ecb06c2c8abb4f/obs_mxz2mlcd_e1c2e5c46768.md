---
type: CommandRun
title: Inspected MCP config defaults and config.yaml mcp_servers
description: Ran sed on config_defaults.py lines 515-545 and parsed config.yaml via python3 -c
resource: agentmemory://observation/obs_mxz2mlcd_e1c2e5c46768
tags: ["MCP configuration", "config_defaults.py", "config.yaml mcp_servers", "MCP server discovery concurrency", "auto_reload_on_config_change", "commandrun"]
timestamp: 2026-12-22T19:02:36.685465+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 3
confidence: 1
---
# Summary

A terminal command inspected MCP-related configuration defaults in hermes_cli/config_defaults.py and queried config.yaml's mcp and mcp_servers sections. The top-level mcp key is None, but 19 MCP servers are defined under mcp_servers. The command was auto-approved despite the -c flag restriction. No changes were made; this was read-only investigation.

## Facts
- Command ran in ~/.hermes with exit_code 0, duration 3957ms
- config_defaults.py shows mcp_discovery_timeout: 1.5, mcp_single_query_discovery_timeout: 15.0
- mcp.auto_reload_on_config_change: True; mcp.discovery_concurrency: 4
- tool_output limits: max_bytes 50000, max_lines 2000, max_line_length 2000
- tool_loop_guardrails: warnings_enabled True, hard_stop_enabled False, non_interactive_hard_stop_enabled True
- config.yaml top-level mcp key is None
- config.yaml mcp_servers keys: agentmemory, apple-mcp, basic-memory, browser-tools, canva, cloudflare, comfyui, docmost, hugging_face, iMCP, paypal, puppeteer, redmine, robinhood, stripe, zen, NextCloud, BTT, ollama-router
- Command was flagged for script execution via -c flag and auto-approved by saved 'always' approval

## Concepts
- MCP configuration
- config_defaults.py
- config.yaml mcp_servers
- MCP server discovery concurrency
- auto_reload_on_config_change

## Files
- `~/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `/home/davec/.hermes/config.yaml`

_Importance: 3 · Confidence: 1_
