---
type: CommandRun
title: Enable docmost MCP server via Hermes CLI
description: MCP server configuration and activation
resource: agentmemory://observation/obs_mxz2z9l3_3da6a090de41
tags: ["MCP server management", "Hermes CLI", "YAML configuration", "commandrun"]
timestamp: 2026-12-22T19:12:27.975569+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A terminal command enabled the 'docmost' MCP server through the Hermes CLI and verified the configuration by reading the YAML config file. The operation completed successfully with exit code 0, adding docmost to the list of enabled MCP servers alongside agentmemory and cloudflare. The command triggered a script-execution warning but was auto-approved via a saved user approval.

## Facts
- Command executed: hermes mcp enable docmost
- Exit code: 0, status: ok
- Duration: 15355 ms
- Config file read: /home/davec/.hermes/config.yaml
- Enabled MCP servers after activation: agentmemory, cloudflare, docmost
- Command was flagged for script execution via -c flag but auto-approved

## Concepts
- MCP server management
- Hermes CLI
- YAML configuration

## Files
- `/home/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
