---
type: Search
title: Search cwd references across Hermes Python code
description: Search in /Users/davec/.hermes/hermes-agent for terminal cwd and HERMES_DESKTOP_CWD usage
resource: agentmemory://observation/obs_mtk2r4kd_35f03a72cc08
tags: ["terminal working directory", "cwd handling", "HERMES_DESKTOP_CWD", "Python codebase search", "search_files", "search"]
timestamp: 2026-09-02T12:30:46.232532+00:00
source: agentmemory
session_id: 20260902_071201_524efa
importance: 4
confidence: 1
---
# Summary

A Python codebase search looked for terminal working-directory handling and HERMES_DESKTOP_CWD references. The results show cwd logic is spread across CLI, cron, tools, gateway, and TUI code, which is relevant for tracing terminal CWD behavior.

## Facts
- Search returned 95 matches across 15 Python files with output_mode count.
- Highest counts: tui_gateway/server.py 27, tools/file_tools.py 13, cron/scheduler.py 12, cli.py 9, tools/file_operations.py 9.
- Other counts: cron/lifecycle_guard.py 4, gateway/run.py 4, gateway/cwd_placeholder.py 3, tools/delegate_tool.py 3, tools/environments/base.py 3, scripts/release.py 2, tools/code_execution_tool.py 2, tools/environments/local.py 2, tui_gateway/methods_config.py 1, agent/tool_executor.py 1.
- Pattern searched was terminal\.cwd|terminal.*cwd|cwd.*terminal|HERMES_DESKTOP_CWD.

## Concepts
- terminal working directory
- cwd handling
- HERMES_DESKTOP_CWD
- Python codebase search
- search_files

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/cron/scheduler.py`
- `/Users/davec/.hermes/hermes-agent/tools/file_tools.py`
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/tools/file_operations.py`
- `/Users/davec/.hermes/hermes-agent/cron/lifecycle_guard.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`
- `/Users/davec/.hermes/hermes-agent/scripts/release.py`
- `/Users/davec/.hermes/hermes-agent/tools/code_execution_tool.py`
- `/Users/davec/.hermes/hermes-agent/tools/environments/local.py`
- `/Users/davec/.hermes/hermes-agent/gateway/cwd_placeholder.py`
- `/Users/davec/.hermes/hermes-agent/tools/delegate_tool.py`
- `/Users/davec/.hermes/hermes-agent/tools/environments/base.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_config.py`
- `/Users/davec/.hermes/hermes-agent/agent/tool_executor.py`

_Importance: 4 · Confidence: 1_
