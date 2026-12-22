---
type: Search
title: Search for dispatcher/dispatch in hermes_cli Python files
description: 40 Python files matched under /Users/davec/.hermes/hermes-agent/hermes_cli
resource: agentmemory://observation/obs_muqjfvj3_3d8d27986354
tags: ["dispatcher", "dispatch", "Python CLI", "Hermes agent", "Kanban", "web router", "plugin/hook", "search"]
timestamp: 2026-10-02T05:44:14.172948+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 3
confidence: 1
---
# Summary

A search across the Hermes CLI Python codebase returned 40 files containing dispatcher or dispatch. The matches cover command execution, kanban dispatch, gateway/web handlers, plugins/hooks, and subcommand modules, indicating dispatch logic is distributed across the CLI architecture. This helps locate relevant entry points and routing code.

## Facts
- Search used glob *.py, pattern dispatcher|dispatch, path /Users/davec/.hermes/hermes-agent/hermes_cli, limit 40, and output_mode files_only.
- total_count was 40, and all 40 returned files were listed.
- Matches span core CLI modules such as console_engine.py, gateway.py, cli_single_query.py, and oneshot.py.
- Matches include kanban dispatch-related files including kanban_db_dispatch.py, kanban_boards.py, kanban_parser.py, and kanban_db_graph.py.
- Matches include web routers and proxy modules such as web_routers/chat_ws.py, web_routers/tools.py, web_routers/oauth.py, proxy/sse_done.py, and web_server_oauth.py.
- Matches include plugin/hook/session/subcommand modules such as plugins.py, hooks.py, subcommands/gateway.py, subcommands/mcp.py, subcommands/pause.py, and subcommands/worktree.py.

## Concepts
- dispatcher
- dispatch
- Python CLI
- Hermes agent
- Kanban
- web router
- plugin/hook

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/console_engine.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/platform_actions.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_parser.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/plugins_activation.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/goals.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/send_cmd.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/auth.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_stream_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_single_query.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/plugins.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_connect.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_graph.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/sessions_cmd.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/hooks.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/projects_cmd.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_routers/oauth.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_info_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/gateway.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_boards.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/doctor_tools.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_routers/chat_ws.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/proxy/sse_done.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/dashboard_auth/cookies.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/container_boot.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_routers/tools.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/dashboard_auth/registry.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/subcommands/sessions.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/skills_hub.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_server_oauth.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/subcommands/worktree.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/oneshot.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/goal_command.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/subcommands/gateway.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/subcommands/secrets.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/subcommands/egress.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/subcommands/dashboard.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/subcommands/pause.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/subcommands/mcp.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main_provider_setup.py`

_Importance: 3 · Confidence: 1_
