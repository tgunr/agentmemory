---
type: CommandRun
title: MCP server config prune diff vs backup
description: Inspected ~/.hermes/config.yaml enabled states and compared to pre-prune backup
resource: agentmemory://observation/obs_mxz2opgs_b3cd691ecc9c
tags: ["MCP server configuration", "YAML config diff", "config prune", "commandrun"]
timestamp: 2026-12-22T19:04:15.340754+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A Python script inspected the MCP server enabled states in ~/.hermes/config.yaml and diffed them against a pre-prune backup. The current config has agentmemory, cloudflare, and docmost enabled, while redmine, zen, and ollama-router are disabled. The diff confirms ollama-router was flipped from true to false, and redmine/zen changed from null to false, indicating an MCP server prune operation occurred.

## Facts
- agentmemory enabled=True, cloudflare enabled=True, docmost enabled=None
- redmine enabled=False, zen enabled=False, ollama-router enabled=False
- total enabled list: ['agentmemory', 'cloudflare', 'docmost']
- diff vs backup: redmine null→false, zen null→false, ollama-router true→false
- command exit code 1 due to diff finding differences; auto-approved via saved 'always' approval
- backup file: /home/davec/.hermes/config.yaml.bak-20261222T130202Z-pre-mcp-prune

## Concepts
- MCP server configuration
- YAML config diff
- config prune

## Files
- `~/.hermes/config.yaml`
- `/home/davec/.hermes/config.yaml.bak-20261222T130202Z-pre-mcp-prune`

_Importance: 5 · Confidence: 1_
