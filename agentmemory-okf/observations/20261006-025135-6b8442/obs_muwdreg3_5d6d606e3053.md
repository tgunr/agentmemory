---
type: Search
title: Python files matching context/config patterns in hermes-agent
description: post_tool_call hook via search_files
resource: agentmemory://observation/obs_muwdreg3_5d6d606e3053
tags: ["file search", "pattern matching", "hermes-agent project structure", "search"]
timestamp: 2026-10-06T07:51:51.266081+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 3
confidence: 1
---
# Summary

A post_tool_call search_files hook queried the hermes-agent directory for Python files matching context file naming patterns such as AGENTS.md, CLAUDE.md, project_context, or context_files. Despite the pattern targeting markdown/config files, all 30 returned results are Python implementation files spanning agent orchestration, cron scheduling, gateway auth, TUI gateway sessions, file tool guards, scripts, and evals, indicating the project uses Python modules rather than markdown context files for project configuration and agent context.

## Facts
- Search performed in /Users/davec/.hermes/hermes-agent with pattern AGENTS\.md|CLAUDE\.md|project_context|context_files
- File glob *.py, output_mode files_only, limit 30
- Total count returned: 30 files
- All results are Python files across agent, cron, gateway, tui_gateway, tools, scripts, and evals subdirectories
- Notable files include agent/relay_runtime.py, cron/scheduler.py, gateway/authz_mixin.py, tools/file_operations.py, and evals/token_accounting/display_provenance.py

## Concepts
- file search
- pattern matching
- hermes-agent project structure

## Files
- `/Users/davec/.hermes/hermes-agent/agent/relay_runtime.py`
- `/Users/davec/.hermes/hermes-agent/optional-skills/migration/openclaw-migration/scripts/openclaw_to_hermes.py`
- `/Users/davec/.hermes/hermes-agent/agent/curator.py`
- `/Users/davec/.hermes/hermes-agent/cron/scheduler_provider.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_session.py`
- `/Users/davec/.hermes/hermes-agent/cron/scheduler.py`
- `/Users/davec/.hermes/hermes-agent/agent/anthropic_adapter.py`
- `/Users/davec/.hermes/hermes-agent/agent/background_review.py`
- `/Users/davec/.hermes/hermes-agent/tools/file_tools_write_guards.py`
- `/Users/davec/.hermes/hermes-agent/tools/delegate_tool.py`
- `/Users/davec/.hermes/hermes-agent/tools/file_operations.py`
- `/Users/davec/.hermes/hermes-agent/run_agent.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/sessions.py`
- `/Users/davec/.hermes/hermes-agent/batch_runner.py`
- `/Users/davec/.hermes/hermes-agent/gateway/authz_mixin.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run_turn_runner.py`
- `/Users/davec/.hermes/hermes-agent/scripts/check_profile_scope_patterns.py`
- `/Users/davec/.hermes/hermes-agent/scripts/ci/check_os_marker_fakes.py`
- `/Users/davec/.hermes/hermes-agent/evals/fanout_resource_bench.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/evals/subagent_process_handoff/stress_handoff_live.py`
- `/Users/davec/.hermes/hermes-agent/agent/search_policy.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run_agent_cache.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run_inbound.py`
- `/Users/davec/.hermes/hermes-agent/evals/core_tool_deferral/worker.py`
- `/Users/davec/.hermes/hermes-agent/evals/token_accounting/worktree_prompt_prefix.py`
- `/Users/davec/.hermes/hermes-agent/scripts/releases/authors_legacy.py`
- `/Users/davec/.hermes/hermes-agent/evals/token_accounting/replay_gates.py`
- `/Users/davec/.hermes/hermes-agent/evals/token_accounting/ab_image_cost_calibration.py`
- `/Users/davec/.hermes/hermes-agent/evals/token_accounting/display_provenance.py`

_Importance: 3 · Confidence: 1_
