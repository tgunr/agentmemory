---
type: CommandRun
title: Inspect Hermes config path, profiles, and MCP disable code
description: Hermes CLI configuration and profile status checked
resource: agentmemory://observation/obs_mxz2kqdc_8e59a9108662
tags: ["Hermes CLI", "MCP configuration", "profile management", "commandrun"]
timestamp: 2026-12-22T19:01:09.888432+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

The command inspected the active Hermes configuration location, listed all profiles and gateway states, and located the MCP disable implementation. It also surfaced a profile credential-sharing warning that blocks multiplexed gateway migration until resolved.

## Facts
- `hermes config path` returned `/home/davec/.hermes/config.yaml`.
- Profile list shows `Paid (default)`, `ctc`, `free`, and `systems`, all with running gateways.
- Warning: profile `systems` shares its email credential with the default profile and must get its own bot or remove the token before multiplexed gateway migration.
- `cmd_mcp_disable` calls `save_mcp_server_enabled(name, False)` and reports success or an error.
- MCP usage documents `hermes mcp enable|disable <name>` for config or plugin servers.

## Concepts
- Hermes CLI
- MCP configuration
- profile management

## Files
- `hermes-agent/hermes_cli/mcp_config.py`

_Importance: 4 · Confidence: 1_
