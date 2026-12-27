---
type: CommandRun
title: Disabled three MCP servers via hermes CLI
description: Ran hermes mcp disable for zen, ollama-router, redmine and verified with hermes mcp list
resource: agentmemory://observation/obs_mxz2ogom_98d37046d516
tags: ["MCP server management", "hermes CLI", "MCP server disable", "commandrun"]
timestamp: 2026-12-22T19:04:03.958618+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 5
confidence: 1
---
# Summary

A terminal command disabled three MCP servers (zen, ollama-router, redmine) using the hermes CLI, then verified the change with hermes mcp list. All three target servers now appear as disabled in the server list, confirming the configuration change took effect successfully.

## Facts
- Disabled MCP servers: zen, ollama-router, redmine
- Verification via hermes mcp list shows all three as ✗ disabled
- Command completed with exit code 0 and no error message
- Command duration was 17272ms
- Other servers (agentmemory, docmost, cloudflare) remain enabled

## Concepts
- MCP server management
- hermes CLI
- MCP server disable

## Files
- `~/.hermes`

_Importance: 5 · Confidence: 1_
