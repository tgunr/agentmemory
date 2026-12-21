---
type: Search
title: Python file search in hermes-agent codebase
description: Searched *.py for degraded_reference_policy|free-mix|moa.*aggregator patterns
resource: agentmemory://observation/obs_muo1tnnh_6926f967b28f
tags: ["Python file search", "MOA aggregator pattern", "hermes-agent codebase", "search"]
timestamp: 2026-09-30T11:55:31.705300+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 2
confidence: 1
---
# Summary

A file search was executed across the Hermes agent codebase to locate Python files matching regex patterns related to degraded reference policy, free-mix, and MOA aggregator concepts. The search returned 30 files distributed across agent logic, CLI configuration, TUI gateway, and test directories, indicating these patterns are referenced throughout the codebase.

## Facts
- Tool used: search_files
- Search path: /Users/davec/.hermes/hermes-agent
- File glob: *.py, limit: 30, output_mode: files_only
- Pattern: degraded_reference_policy|free-mix|moa.*aggregator
- Total count returned: 30 files
- Files span directories: tui_gateway, gateway, agent, evals, hermes_cli, tests
- Notable MOA-related files: agent/moa_loop.py, hermes_cli/moa_config.py, tests/tui_gateway/test_moa_reference_emit.py, tests/agent/test_moa_progress.py, tests/agent/test_moa_loop_mode.py

## Concepts
- Python file search
- MOA aggregator pattern
- hermes-agent codebase

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/tool_progress.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/events.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run_turn.py`
- `/Users/davec/.hermes/hermes-agent/agent/turn_request_assembly.py`
- `/Users/davec/.hermes/hermes-agent/evals/postmortem/review_probes/deadline_probe.py`
- `/Users/davec/.hermes/hermes-agent/agent/aux_accounting.py`
- `/Users/davec/.hermes/hermes-agent/agent/turn_context.py`
- `/Users/davec/.hermes/hermes-agent/agent/agent_init.py`
- `/Users/davec/.hermes/hermes-agent/agent/agent_runtime_helpers.py`
- `/Users/davec/.hermes/hermes-agent/agent/auxiliary_client.py`
- `/Users/davec/.hermes/hermes-agent/agent/turn_usage.py`
- `/Users/davec/.hermes/hermes-agent/agent/moa_loop.py`
- `/Users/davec/.hermes/hermes-agent/agent/model_metadata.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/inventory.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/banner.py`
- `/Users/davec/.hermes/hermes-agent/tests/tui_gateway/test_show_reasoning_display_gate.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/cli_model_switch_mixin.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/moa_config.py`
- `/Users/davec/.hermes/hermes-agent/tests/tui_gateway/test_moa_reference_emit.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_routers/models.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_moa_numeric_config.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_config_rmw_lock.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_backup.py`
- `/Users/davec/.hermes/hermes-agent/tests/agent/test_moa_progress.py`
- `/Users/davec/.hermes/hermes-agent/tests/agent/test_relay_llm.py`
- `/Users/davec/.hermes/hermes-agent/tests/agent/test_moa_loop_mode.py`
- `/Users/davec/.hermes/hermes-agent/tests/agent/test_moa_reasoning_effort.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/models_catalog_static.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_models.py`

_Importance: 2 · Confidence: 1_
