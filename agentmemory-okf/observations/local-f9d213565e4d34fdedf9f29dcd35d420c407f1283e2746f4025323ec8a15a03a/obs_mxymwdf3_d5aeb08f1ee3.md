---
type: CommandRun
title: Listed hermes connectors and searched for youtube connector
description: execute_code ran terminal commands via hermes_tools
resource: agentmemory://observation/obs_mxymwdf3_d5aeb08f1ee3
tags: ["hermes connectors", "MCP (Model Context Protocol)", "connector management", "commandrun"]
timestamp: 2026-12-22T11:42:19.119941+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

An execute_code call ran three terminal commands to inspect hermes connectors: listing all connectors (all 58 were "not connected"), grepping for youtube-related connector files (none found), and listing the connectors directory. This indicates no youtube connector exists in the local hermes-agent tools directory and no connectors are currently connected.

## Facts
- Tool execute_code ran 3 terminal commands with timeout=90, duration_ms=9817, exit_code=0, is_error=false
- hermes connectors list showed 58 connectors, all with status "not connected" (e.g., adobe_marketing_agent_mcp, slack, stripe_mcp, notion, linear, jira)
- grep -rn 'youtube' ~/.hermes/hermes-agent/tools/connectors -ril returned no results
- Connector directory contents include: account.py, catalog.py, catalog_tool.py, contract.py, data_use.py, dispatch.py, gateway, __init__.py, live.py, managed.py, mcp_launch.py, mcp_oauth.py, mcp_ops.py, mcp.py, operation.py, portal, __pycache__, run.py, search.py, targets.py, tool.py, turn.py
- task_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
- Kernel mode: session, reused=true, execution_count=57

## Concepts
- hermes connectors
- MCP (Model Context Protocol)
- connector management

## Files
- `~/.hermes/hermes-agent/tools/connectors`
- `~/.hermes/hermes-agent/tools/connectors/account.py`
- `~/.hermes/hermes-agent/tools/connectors/catalog.py`
- `~/.hermes/hermes-agent/tools/connectors/mcp.py`
- `~/.hermes/hermes-agent/tools/connectors/tool.py`

_Importance: 4 · Confidence: 1_
