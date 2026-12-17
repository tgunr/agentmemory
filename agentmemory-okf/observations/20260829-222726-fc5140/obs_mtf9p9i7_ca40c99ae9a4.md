---
type: CommandRun
title: Inspect Hermes serve processes and MCP server configurations
description: Checking active Hermes profiles and mcp_servers existence in config files
resource: agentmemory://observation/obs_mtf9p9i7_ca40c99ae9a4
tags: ["Hermes service", "MCP servers", "configuration management", "commandrun"]
timestamp: 2026-08-30T03:46:25.755352+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

The command inspected the environment to determine if Hermes processes are running with specific profiles and verified the presence of MCP server configurations in both the root and default profile configuration files. This helps establish the current state of the Hermes service architecture and MCP server availability.

## Facts
- No active hermes serve processes with --profile flags were found in the process list.
- The root config (/Users/davec/.hermes/config.yaml) contains an 'mcp_servers:' key.
- The default profile config (/Users/davec/.hermes/profiles/default/config.yaml) also contains an 'mcp_servers:' key.

## Concepts
- Hermes service
- MCP servers
- configuration management

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 4 · Confidence: 1_
