---
type: CommandRun
title: MCP server shutdown and reconciliation code exploration
description: Searched hermes-agent gateway modules for mcp_servers references
resource: agentmemory://observation/obs_mxz2mnxy_2190a92389bd
tags: ["MCP server management", "gateway reconciliation", "mcp_servers configuration", "commandrun"]
timestamp: 2026-12-22T19:02:40.054271+00:00
source: agentmemory
session_id: local-75c92a18a57ea96d11cddb1142ec1e05ca0cfb610a7f8a6b87ecb06c2c8abb4f
importance: 4
confidence: 1
---
# Summary

The agent explored MCP server management code in the Hermes agent codebase, searching for mcp_servers references across gateway modules. The search uncovered shutdown and reconciliation logic distributed across run.py, run_bootstrap.py, run_plugin_rewire.py, run_profile_reconcile.py, and run_turn.py, plus watch-related files for gateway connections and restarts.

## Facts
- Command ran in ~/.hermes, grepping mcp_servers across gateway Python files and listing watch-related files
- _shutdown_mcp_servers_nonblocking defined in hermes-agent/gateway/run.py:4250 with 5s default timeout
- shutdown_mcp_servers called in run_profile_reconcile.py:648-649 via asyncio.to_thread
- reconcile_mcp_servers_with_config used in run_plugin_rewire.py:345-349 and run_profile_reconcile.py:743-748
- Watch-related files found: gateway_connections_watch.py, gateway_restart_watcher.py
- grep completed successfully in 3021ms, exit code 0, no errors

## Concepts
- MCP server management
- gateway reconciliation
- mcp_servers configuration

## Files
- `hermes-agent/gateway/run.py`
- `hermes-agent/gateway/run_bootstrap.py`
- `hermes-agent/gateway/run_plugin_rewire.py`
- `hermes-agent/gateway/run_profile_reconcile.py`
- `hermes-agent/gateway/run_turn.py`
- `hermes-agent/gateway/gateway_connections_watch.py`
- `hermes-agent/gateway/gateway_restart_watcher.py`

_Importance: 4 · Confidence: 1_
