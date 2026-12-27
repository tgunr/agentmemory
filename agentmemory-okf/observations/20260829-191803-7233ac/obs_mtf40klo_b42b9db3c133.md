---
type: file_edit
title: Enable agentmemory MCP server in Hermes config
description: Toggled enabled from false to true in default profile config.yaml
resource: agentmemory://observation/obs_mtf40klo_b42b9db3c133
tags: ["MCP server configuration", "Hermes config", "agentmemory", "feature flag toggle", "file_edit"]
timestamp: 2026-08-30T01:07:15.657676+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 4
confidence: 1
---
# Summary

A patch operation toggled the agentmemory MCP server from disabled to enabled in the Hermes default profile configuration, allowing the standalone.mjs server to run. The change was applied cleanly and passed lint validation.

## Facts
- Changed agentmemory mcp_server enabled: false to enabled: true in /Users/davec/.hermes/profiles/default/config.yaml
- Command path remains /Users/davec/MCP_Local/agentmemory/dist/standalone.mjs
- Patch succeeded; lint status ok with no errors

## Concepts
- MCP server configuration
- Hermes config
- agentmemory
- feature flag toggle

## Files
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 4 · Confidence: 1_
