---
type: file_edit
title: Correct agentmemory wrapper path in MCP troubleshooting doc
description: Patched a documentation reference to point to the correct wrapper script path
resource: agentmemory://observation/obs_mt5kvzic_8f65c82e1f19
tags: ["MCP server configuration", "wrapper script path", "troubleshooting documentation", "file_edit"]
timestamp: 2026-08-23T09:01:53.409514+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 4
confidence: 1
---
# Summary

A documentation example for configuring the agentmemory MCP server used an incorrect wrapper script path under the kilo-hooks directory. The edit updates that example to use the correct agentmemory-hooks path so the troubleshooting guidance matches the actual setup. This is a routine documentation correction.

## Facts
- Patched file: /Users/davec/.hermes/skills/mcp/mcp-troubleshooting/references/kilo-gateway-and-mcp-troubleshooting.md
- Replaced /Volumes/AI/agentmemory-kilo-hooks/agentmemory-wrapper.sh with /Volumes/AI/agentmemory-hooks/agentmemory-wrapper.sh in an MCP server configuration example
- Patch returned success: true; lint was skipped because no linter exists for .md files

## Concepts
- MCP server configuration
- wrapper script path
- troubleshooting documentation

## Files
- `/Users/davec/.hermes/skills/mcp/mcp-troubleshooting/references/kilo-gateway-and-mcp-troubleshooting.md`

_Importance: 4 · Confidence: 1_
