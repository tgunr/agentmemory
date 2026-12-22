---
type: Search
title: Status-related code references found across codebase
description: Search for /status, status command, slash status patterns in Hermes agent
resource: agentmemory://observation/obs_mtc04r6m_91fb801bce57
tags: ["status command", "/api/status endpoint", "TUI status bar", "gateway health monitoring", "memoria de estado / memory status rollup", "search"]
timestamp: 2026-08-27T20:55:13.806319+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 4
confidence: 1
---
# Summary

A codebase search for status-related patterns found 50 matches spanning CLI commands, REST /api/status endpoints, TUI status rendering, gateway health monitoring, and memory status rollups. The results reveal that status functionality is distributed across core state modules, the CLI TUI, gateway services, and certification scripts, with dedicated memory_status.py handling /api/status rollups for issue NS-656.

## Facts
- Search pattern: /status\b|status command|slash.*status across *.{py,ts,js} in /Users/davec/.hermes/hermes-agent
- Total count: 50 matches across multiple files
- Key files with matches: hermes_state_common.py (line 280), hermes_state.py (lines 6129, 9016), cli.py (lines 4701, 5686, 6602, 6616, 13594, 16857, 16868)
- Gateway status files: gateway/status.py (lines 232, 261, 1111, 1121, 1185, 1204, 1265, 1351, 1355, 1356, 1394, 1630, 2452)
- ISO certification script references REST GET /api/status endpoint (scripts/iso-certify.py lines 22, 353, 361, 384, 390)
- gateway/memory_status.py is "Memory status rollup for /api/status (NS-656)"
- References cover CLI slash commands, REST API endpoints, TUI status bar/spinner lines, gateway health persistence, and adapter typing/status lanes

## Concepts
- status command
- /api/status endpoint
- TUI status bar
- gateway health monitoring
- memoria de estado / memory status rollup

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_state_common.py`
- `/Users/davec/.hermes/hermes-agent/hermes_state.py`
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/scripts/iso-certify.py`
- `/Users/davec/.hermes/hermes-agent/gateway/status.py`
- `/Users/davec/.hermes/hermes-agent/gateway/memory_status.py`
- `/Users/davec/.hermes/hermes-agent/tools/managed_tool_gateway.py`
- `/Users/davec/.hermes/hermes-agent/gateway/relay/adapter.py`
- `/Users/davec/.hermes/hermes-agent/agent/conversation_loop.py`
- `/Users/davec/.hermes/hermes-agent/gateway/control_socket.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/event_publisher.py`

_Importance: 4 · Confidence: 1_
