---
type: discovery
title: Located agentmemory data directories and database
description: Found agentmemory installation paths and SQLite database on macOS
resource: agentmemory://observation/obs_mxvxa5rr_1f13cc432f87
tags: ["agentmemory data layout", "SQLite database location", "macOS LaunchAgent", "discovery"]
timestamp: 2026-12-20T14:09:40.020911+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

Search located the agentmemory data layout: configuration and logs under ~/.agentmemory, the SQLite database under ~/data/agentmemory/agentmemory.db, and integration artifacts (observer plugin, conversion script) under ~/.hermes. The LaunchAgent is currently disabled, indicating the service is not auto-running.

## Facts
- Primary data directory: /Users/davec/.agentmemory
- SQLite database: /Users/davec/data/agentmemory/agentmemory.db
- Logs stored in /Users/davec/.agentmemory/logs/ with rotation script rotate-agentmemory-logs.sh
- LaunchAgent plist disabled at ~/Library/LaunchAgents/com.github.agentmemory.plist.disabled-20261219T013907
- Observer plugin at ~/.hermes/plugins/agentmemory_observer with debug log ~/.hermes/agentmemory_observer_debug.log
- Conversion script at ~/.hermes/scripts/okf_to_agentmemory.py
- Trash copy exists at ~/.Trash/MCP_Local/agentmemory

## Concepts
- agentmemory data layout
- SQLite database location
- macOS LaunchAgent

## Files
- `/Users/davec/.agentmemory`
- `/Users/davec/data/agentmemory/agentmemory.db`
- `/Users/davec/.hermes/plugins/agentmemory_observer`
- `/Users/davec/.hermes/scripts/okf_to_agentmemory.py`

_Importance: 5 · Confidence: 1_
