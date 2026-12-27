---
type: CommandRun
title: MCP server config diff and enabled list after prune
description: Compared hermes config backup vs current, listed enabled MCP servers
resource: agentmemory://observation/obs_mxz2uxl3_3d52dfe9d505
tags: ["MCP server configuration", "Hermes config pruning", "YAML config diff", "commandrun"]
timestamp: 2026-12-22T19:09:05.799953+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A diff was run between a pre-MCP-prune Hermes config backup and the current config to verify which MCP servers had their enabled flags toggled. The diff confirmed several servers were disabled or had enabled states changed. The subsequent `hermes mcp list` confirmed three servers remain enabled: agentmemory, cloudflare, and docmost.

## Facts
- Command ran in ~/.hermes, diffing config.yaml.bak-20261222T130202Z-pre-mcp-prune against config.yaml
- Diff showed "enabled": true added at line 651, changed from true to false at line 676, "enabled": false added at lines 702 and 724
- Final enabled MCP servers: agentmemory (/opt/mcp/agentmemory/dist), cloudflare (https://mcp.cloudflare.co, -33 excluded), docmost (/usr/bin/node /opt/mcp/do...)
- Command exit code 0, duration 2403ms, no error; auto-approved due to script execution via -c flag
- Task ID: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f

## Concepts
- MCP server configuration
- Hermes config pruning
- YAML config diff

## Files
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.hermes/config.yaml.bak-20261222T130202Z-pre-mcp-prune`

_Importance: 5 · Confidence: 1_
