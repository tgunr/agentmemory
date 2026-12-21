---
type: Search
title: Python file search for FTS optimization patterns
description: Searched *.py files matching optimize_storage|optimize-storage|fts_optimize_available|v23 in hermes-agent
resource: agentmemory://observation/obs_mt4o4jxx_4a7502cd1131
tags: ["full-text search optimization", "Python codebase pattern matching", "FTS v23 storage optimization", "search"]
timestamp: 2026-08-22T17:44:45.810232+00:00
source: agentmemory
session_id: 20260822_124001_f9efd0
importance: 3
confidence: 1
---
# Summary

A file search was executed across the hermes-agent Python codebase to locate references to storage optimization, full-text search optimization availability, or version v23 markers. Twenty Python files matched the combined pattern, distributed across core state modules, CLI commands, scripts, and tests, indicating broad relevance of FTS/storage optimization features throughout the project.

## Facts
- Search pattern: optimize_storage|optimize-storage|fts_optimize_available|v23
- Scope: /Users/davec/.hermes/hermes-agent, file glob *.py, output mode files_only
- Total count: 20 files matched the pattern
- Matched core files: hermes_state_search.py, agent/curator.py, tools/session_search_tool.py, hermes_state_schema.py, scripts/release.py, hermes_state.py
- CLI matches: hermes_cli/doctor.py, main.py, copilot_auth.py, update_cmd.py, sessions_cmd.py, session_recovery.py, config_defaults.py, web_server.py
- Other matches: hermes_state_common.py and five test files (test_fts_cjk_bigram.py, test_fts_update_of_narrowing.py, test_wal_checkpoint_strategy.py, test_state_db_stats.py, test_hermes_state.py)

## Concepts
- full-text search optimization
- Python codebase pattern matching
- FTS v23 storage optimization

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_state_search.py`
- `/Users/davec/.hermes/hermes-agent/agent/curator.py`
- `/Users/davec/.hermes/hermes-agent/tools/session_search_tool.py`
- `/Users/davec/.hermes/hermes-agent/hermes_state_schema.py`
- `/Users/davec/.hermes/hermes-agent/scripts/release.py`
- `/Users/davec/.hermes/hermes-agent/hermes_state.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/doctor.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/copilot_auth.py`
- `/Users/davec/.hermes/hermes-agent/hermes_state_common.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/update_cmd.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/sessions_cmd.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/session_recovery.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_server.py`
- `/Users/davec/.hermes/hermes-agent/tests/test_fts_cjk_bigram.py`
- `/Users/davec/.hermes/hermes-agent/tests/test_fts_update_of_narrowing.py`
- `/Users/davec/.hermes/hermes-agent/tests/test_wal_checkpoint_strategy.py`
- `/Users/davec/.hermes/hermes-agent/tests/test_state_db_stats.py`
- `/Users/davec/.hermes/hermes-agent/tests/test_hermes_state.py`

_Importance: 3 · Confidence: 1_
