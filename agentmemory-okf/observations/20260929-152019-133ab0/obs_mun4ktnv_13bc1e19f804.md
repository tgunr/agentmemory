---
type: Search
title: Search kanban dispatcher references in hermes-agent
description: File search for kanban and dispatcher co-occurrence across the Hermes agent repository
resource: agentmemory://observation/obs_mun4ktnv_13bc1e19f804
tags: ["kanban dispatcher", "task dispatch", "gateway watchers", "CLI dispatch", "systemd service", "plugin dashboard", "test coverage", "Hermes agent", "search"]
timestamp: 2026-09-29T20:24:52.264523+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 3
confidence: 1
---
# Summary

A repository-wide file search for kanban dispatcher references returned 30 files, showing the dispatcher spans gateway watchers, CLI/database dispatch, plugin dashboard integration, a systemd service, and multiple tests. This helps trace how kanban tasks are dispatched and monitored in the Hermes agent system.

## Facts
- Searched /Users/davec/.hermes/hermes-agent with pattern "kanban.*dispatcher|dispatcher.*kanban" and limit 30, output_mode files_only.
- total_count was 30 matching files.
- Matches include gateway/kanban_watchers_dispatcher.py, gateway/kanban_watchers.py, gateway/kanban_watchers_common.py, and gateway/run_startup.py.
- CLI and database dispatch are represented by hermes_cli/kanban_db_dispatch.py and hermes_cli/kanban_diagnostics.py, with a dispatch lock test at tests/hermes_cli/test_kanban_dispatch_lock.py.
- Dashboard/plugin integration is represented by plugins/kanban/dashboard/plugin_api.py and a systemd unit at plugins/kanban/systemd/hermes-kanban-dispatcher.service.
- Related tests cover notifier behavior (tests/gateway/test_kanban_notifier.py), blocked-task sticky behavior (tests/hermes_cli/test_kanban_blocked_sticky.py), and cron environment isolation (tests/cron/test_cron_kanban_env_isolation.py).
- Documentation and skill references appear in cron/AGENTS.md, background-systems.md, kanban-setup.md, monitoring.md, and sdlc-review/SKILL.md.

## Concepts
- kanban dispatcher
- task dispatch
- gateway watchers
- CLI dispatch
- systemd service
- plugin dashboard
- test coverage
- Hermes agent

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/kanban_watchers_dispatcher.py`
- `/Users/davec/.hermes/hermes-agent/gateway/kanban_watchers.py`
- `/Users/davec/.hermes/hermes-agent/gateway/kanban_watchers_common.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run_startup.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_diagnostics.py`
- `/Users/davec/.hermes/hermes-agent/tools/kanban_tools.py`
- `/Users/davec/.hermes/hermes-agent/plugins/kanban/dashboard/plugin_api.py`
- `/Users/davec/.hermes/hermes-agent/plugins/kanban/systemd/hermes-kanban-dispatcher.service`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_kanban_dispatch_lock.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_kanban_blocked_sticky.py`
- `/Users/davec/.hermes/hermes-agent/tests/gateway/test_kanban_notifier.py`
- `/Users/davec/.hermes/hermes-agent/tests/cron/test_cron_kanban_env_isolation.py`

_Importance: 3 · Confidence: 1_
