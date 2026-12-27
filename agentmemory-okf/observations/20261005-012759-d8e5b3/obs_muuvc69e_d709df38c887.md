---
type: Search
title: Search for "moa|Mixture of Agents" across repo
description: files_only mode, limit 30, path /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_muuvc69e_d709df38c887
tags: ["Mixture of Agents", "MOA", "agent runtime", "search"]
timestamp: 2026-10-05T06:28:21.552488+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 4
confidence: 1
---
# Summary

A repository-wide search for "moa" or "Mixture of Agents" returned 30 matching files, spanning gateway, TUI gateway, CLI, cron, tools, skills, tests, and generated contract artifacts. This indicates MOA (Mixture of Agents) logic is referenced broadly across the agent runtime and UI layers, with dedicated tests for progress and one-shot restore behavior.

## Facts
- 30 files matched the pattern "moa|Mixture of Agents"
- Includes gateway run files: run.py, run_turn.py, run_turn_runner.py, run_inbound.py, run_agent_cache.py, turn_context.py, slash_commands_model.py
- Includes tui_gateway files: server.py, prompt_turn.py, methods_tools.py, slash_worker.py, tool_progress.py, contracts/events.py
- Includes tests: tests/agent/test_moa_progress.py, tests/gateway/test_moa_one_shot_restore.py
- Includes cli.py, cron/scheduler.py, tools/delegate_tool_dispatch.py, tools/AGENTS.md
- Includes skills references and generated gateway contract files (apps/shared, apps/desktop)

## Concepts
- Mixture of Agents
- MOA
- agent runtime

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/cron/scheduler.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run_inbound.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run_turn.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run_turn_runner.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run_agent_cache.py`
- `/Users/davec/.hermes/hermes-agent/gateway/slash_commands_model.py`
- `/Users/davec/.hermes/hermes-agent/gateway/turn_context.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_tools.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/slash_worker.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/tool_progress.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`
- `/Users/davec/.hermes/hermes-agent/tools/delegate_tool_dispatch.py`
- `/Users/davec/.hermes/hermes-agent/tools/AGENTS.md`
- `/Users/davec/.hermes/hermes-agent/tests/agent/test_moa_progress.py`
- `/Users/davec/.hermes/hermes-agent/tests/gateway/test_moa_one_shot_restore.py`

_Importance: 4 · Confidence: 1_
