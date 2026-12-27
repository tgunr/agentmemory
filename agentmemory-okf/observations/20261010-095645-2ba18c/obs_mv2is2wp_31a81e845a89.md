---
type: Search
title: Search for state usage patterns across Python codebase
description: Searched *.py files for dictionary keys and parameters containing "state"
resource: agentmemory://observation/obs_mv2is2wp_31a81e845a89
tags: ["state parameter", "dictionary state key", "OAuth state", "API state management", "search"]
timestamp: 2026-10-10T14:58:58.101564+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 4
confidence: 1
---
# Summary

A code search was performed across the Python codebase to locate all usages of "state" as dictionary keys or function parameters. The search found 30 matches distributed across achievement dashboards, OAuth flows, TUI gateway methods, platform resolvers, evals, and gateway status handlers, indicating widespread state management patterns throughout the application.

## Facts
- Search returned 30 matches across 17+ files in the hermes-agent project
- Matches include dictionary keys like "state": state, "state": state_of(h), and function parameters state=state
- Files span plugins/hermes-achievements, plugins/dashboard_auth, skills/productivity/google-workspace, acp_adapter, tui_gateway, hermes_platform, evals, gateway, agent, and scripts directories
- Notable files: plugin_api.py lines 394-436, _shared.py line 142, setup.py lines 247-313, server.py line 861, methods_session.py lines 1451-1823
- Output format was path-grouped with line numbers and content for each match

## Concepts
- state parameter
- dictionary state key
- OAuth state
- API state management

## Files
- `/Users/davec/.hermes/hermes-agent/plugins/hermes-achievements/dashboard/plugin_api.py`
- `/Users/davec/.hermes/hermes-agent/plugins/dashboard_auth/_shared.py`
- `/Users/davec/.hermes/hermes-agent/skills/productivity/google-workspace/scripts/setup.py`
- `/Users/davec/.hermes/hermes-agent/acp_adapter/server.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_session.py`
- `/Users/davec/.hermes/hermes-agent/hermes_platform/resolver/availability.py`
- `/Users/davec/.hermes/hermes-agent/evals/desktop_mcp_oauth/backend_http_fixture.py`
- `/Users/davec/.hermes/hermes-agent/skills/productivity/maps/scripts/maps_client.py`
- `/Users/davec/.hermes/hermes-agent/gateway/readiness.py`
- `/Users/davec/.hermes/hermes-agent/hermes_state_gateway.py`
- `/Users/davec/.hermes/hermes-agent/gateway/slash_commands_status.py`
- `/Users/davec/.hermes/hermes-agent/scripts/render-builds-table.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/jev_arm.py`
- `/Users/davec/.hermes/hermes-agent/agent/learning_graph.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_voice.py`
- `/Users/davec/.hermes/hermes-agent/plugins/platforms/a2a/protocol.py`

_Importance: 4 · Confidence: 1_
