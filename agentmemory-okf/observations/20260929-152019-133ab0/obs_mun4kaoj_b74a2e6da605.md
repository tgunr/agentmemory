---
type: Search
title: Search found 20 files with dispatcher/worker spawn patterns
description: Pattern search in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_mun4kaoj_b74a2e6da605
tags: ["worker dispatch", "process spawn", "TUI gateway", "cron scheduler", "Hermes agent architecture", "test isolation", "search"]
timestamp: 2026-09-29T20:24:27.659348+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 3
confidence: 1
---
# Summary

A repository-wide search for dispatcher and worker spawn patterns returned 20 files. The hits span TUI gateway worker/session code, cron tests, scheduler modules, agent utilities, and Hermes skill references, indicating worker lifecycle and dispatch concerns across multiple subsystems.

## Facts
- Searched /Users/davec/.hermes/hermes-agent with pattern "dispatcher.*spawn|spawn.*worker|hermes_cli\\.main.*worker", limit 20, output_mode files_only.
- The search returned total_count 20 matching files.
- Relevant gateway/worker files include tui_gateway/slash_worker.py, tui_gateway/agent_callbacks.py, tui_gateway/session_lifecycle.py, and tui_gateway/server.py.
- Worker and cron test coverage includes tests/cron/test_restart_safe_worker.py, tests/cron/test_cron_kanban_env_isolation.py, tests/cron/test_cron_direct_api_call.py, and tests/gateway/test_kanban_notifier.py.
- Additional hits include cron scheduler files, model_tools.py, agent utilities, a web i18n string file, and Hermes skill reference docs.

## Concepts
- worker dispatch
- process spawn
- TUI gateway
- cron scheduler
- Hermes agent architecture
- test isolation

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/slash_worker.py`
- `/Users/davec/.hermes/hermes-agent/agent/curator.py`
- `/Users/davec/.hermes/hermes-agent/agent/activity_tracking.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/agent_callbacks.py`
- `/Users/davec/.hermes/hermes-agent/agent/title_generator.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/session_lifecycle.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/web/src/i18n/en.ts`
- `/Users/davec/.hermes/hermes-agent/model_tools.py`
- `/Users/davec/.hermes/hermes-agent/agent/skill_utils.py`
- `/Users/davec/.hermes/hermes-agent/agent/file_safety.py`
- `/Users/davec/.hermes/hermes-agent/tests/cron/test_cron_kanban_env_isolation.py`
- `/Users/davec/.hermes/hermes-agent/tests/cron/test_cron_direct_api_call.py`
- `/Users/davec/.hermes/hermes-agent/tests/cron/test_restart_safe_worker.py`
- `/Users/davec/.hermes/hermes-agent/skills/autonomous-ai-agents/hermes-agent/references/background-systems.md`
- `/Users/davec/.hermes/hermes-agent/skills/autonomous-ai-agents/hermes-agent/references/delegate-ta[REDACTED_SECRET].md`
- `/Users/davec/.hermes/hermes-agent/cron/scheduler_diagnostics.py`
- `/Users/davec/.hermes/hermes-agent/cron/AGENTS.md`
- `/Users/davec/.hermes/hermes-agent/tests/gateway/test_kanban_notifier.py`
- `/Users/davec/.hermes/hermes-agent/cron/scheduler.py`

_Importance: 3 · Confidence: 1_
