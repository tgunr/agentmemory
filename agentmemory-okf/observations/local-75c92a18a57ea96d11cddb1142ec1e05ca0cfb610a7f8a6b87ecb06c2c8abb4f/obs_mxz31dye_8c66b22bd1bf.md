---
type: CommandRun
title: MCP process and error diagnostics in ~/.hermes
description: Terminal command checking MCP helper processes, recent errors, and backup config
resource: agentmemory://observation/obs_mxz31dye_8c66b22bd1bf
tags: ["MCP server management", "proceso MCP", "OAuth authentication", "process memory monitoring", "configuración de respaldo", "commandrun"]
timestamp: 2026-12-22T19:14:06.950360+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A diagnostic terminal command was executed in ~/.hermes to check remaining MCP helper processes, recent MCP-related errors, and verify a pre-prune backup config exists. The output shows 12 MCP helper processes still running at 804 MB total RSS, with multiple MCP servers failing due to missing binaries or missing OAuth tokens. A backup configuration file from before the MCP prune operation is present.

## Facts
- 12 MCP helper processes remain running, consuming 804 MB total RSS
- hugging_face MCP server failed OAuth authentication (non-interactive, no cached tokens)
- browser-tools MCP server failed permanently: /opt/homebrew/bin/browser-tools-mcp not found
- comfyui MCP server failed permanently: /Users/davec/.hermes/node/bin/comfyui-mcp not found
- agentmemory enabled=True, cloudflare enabled=True, docmost enabled=None, redmine enabled=False, zen enabled=False, ollama-router enabled=False
- Backup config exists at /home/davec/.hermes/config.yaml.bak-20261222T130202Z-pre-mcp-prune
- Task ID: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f

## Concepts
- MCP server management
- proceso MCP
- OAuth authentication
- process memory monitoring
- configuración de respaldo

## Files
- `/home/davec/.hermes/logs/errors.log`
- `/home/davec/.hermes/config.yaml.bak-20261222T130202Z-pre-mcp-prune`
- `/home/davec/.hermes/mcp-tokens/hugging_face.json`

_Importance: 5 · Confidence: 1_
