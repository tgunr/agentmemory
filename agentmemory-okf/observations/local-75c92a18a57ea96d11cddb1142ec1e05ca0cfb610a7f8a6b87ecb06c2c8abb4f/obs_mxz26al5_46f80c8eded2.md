---
type: CommandRun
title: Hermes MCP zen server inspection and subcommand help
description: Terminal command run in ~/.hermes with exit code 0
resource: agentmemory://observation/obs_mxz26al5_46f80c8eded2
tags: ["MCP server management", "hermes CLI", "stdio transport", "commandrun"]
timestamp: 2026-12-22T18:49:56.249247+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command to inspect the Hermes MCP configuration for the "zen" server and to view help output for the mcp disable, remove, and list subcommands. The output confirms the zen MCP server is enabled via stdio transport pointing to a virtualenv Python at /opt/mcp/zen-mcp-server/.venv/bin/python. This establishes the available MCP management commands and their argument signatures.

## Facts
- MCP Server "zen" is enabled, using stdio transport
- zen server target: /opt/mcp/zen-mcp-server/.venv/bin/python
- hermes mcp disable requires a positional "name" argument
- hermes mcp remove requires a positional "name" argument
- hermes mcp list supports optional [--json] flag for machine-readable output
- Command duration was 7113 ms with no error

## Concepts
- MCP server management
- hermes CLI
- stdio transport

## Files
- `~/.hermes`
- `/opt/mcp/zen-mcp-server/.venv/bin/python`

_Importance: 3 · Confidence: 1_
