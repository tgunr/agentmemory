---
type: Search
title: Search for TERMINAL_CWD usage
description: Investigating how the current working directory is propagated via environment variables
resource: agentmemory://observation/obs_mtk36axh_f994fdf61152
tags: ["environment variable propagation", "subprocess environment", "workspace context", "TERMINAL_CWD", "search"]
timestamp: 2026-09-02T12:42:34.321239+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 6
confidence: 1
---
# Summary

The search identified multiple locations where the `TERMINAL_CWD` environment variable is read from or written to. This variable is critical for maintaining workspace context across subprocesses and different components like the web server, CLI commands, and Kanban database.

## Facts
- TERMINAL_CWD is used as a fallback or primary workspace indicator in several modules.
- cli_commands_mixin.py uses os.getenv("TERMINAL_CWD", os.getcwd()) to determine context.
- web_server.py retrieves cwd from cfg_terminal or os.environ.get("TERMINAL_CWD").
- kanban_db.py and main.py explicitly inject "TERMINAL_CWD" into subprocess environments.
- The variable bridges terminal.cwd to the agent's internal environment.

## Concepts
- environment variable propagation
- subprocess environment
- workspace context
- TERMINAL_CWD

## Files
- `~/.hermes/hermes-agent/hermes_cli/plugins.py`
- `~/.hermes/hermes-agent/hermes_cli/web_server.py`
- `~/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `~/.hermes/hermes-agent/hermes_cli/cli_commands_mixin.py`
- `~/.hermes/hermes-agent/hermes_cli/kanban_db.py`
- `~/.hermes/hermes-agent/hermes_cli/main.py`
- `~/.hermes/hermes-agent/hermes_cli/doctor.py`

_Importance: 6 · Confidence: 1_
