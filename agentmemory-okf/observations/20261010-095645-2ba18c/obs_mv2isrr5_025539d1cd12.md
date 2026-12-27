---
type: Search
title: Search for state and length constraint messages in Python files
description: Searched *.py files under /Users/davec/.hermes/hermes-agent for patterns like "state must be", "must be at most", "at most 8000", "8000 characters"
resource: agentmemory://observation/obs_mv2isrr5_025539d1cd12
tags: ["state validation", "length limit enforcement", "Python code search", "search"]
timestamp: 2026-10-10T14:59:30.302588+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 5
confidence: 1
---
# Summary

A content search across Python files in the hermes-agent repository returned 10 matches for state constraint and length-limit patterns. Matches span CLI code, web routers, and test files, including validation error messages ("must be at most"), state drainage checks, and state-recovery requirements. This reveals where state size limits and state validity assertions are enforced across the codebase.

## Facts
- 10 total matches found across 10 Python files
- hermes_cli/slack_cli.py line 107: "long description must be at most"
- hermes_cli/web_routers/memory_providers.py line 437: ValueError "'{field['key']}' must be at most {maximum}"
- tests/agent/test_ctx_halving_fix.py line 51: "max_tokens must be at most 10000 given your prompt"
- tests/plugins/test_langfuse_plugin.py line 1584: "state must be drained"
- tests/gateway/test_gateway_shutdown.py line 315: "final state must be 'running', got: ..."
- Other matches relate to cron state, flat-install state, docker environment, and live-migration end state

## Concepts
- state validation
- length limit enforcement
- Python code search

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/slack_cli.py`
- `/Users/davec/.hermes/hermes-agent/tests/cron/test_cron_multiplex_tick_ownership.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_routers/memory_providers.py`
- `/Users/davec/.hermes/hermes-agent/tests/agent/test_ctx_halving_fix.py`
- `/Users/davec/.hermes/hermes-agent/tests/plugins/test_langfuse_plugin.py`
- `/Users/davec/.hermes/hermes-agent/tests/tools/test_docker_environment.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_update_flat_install_state_gitignore.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_cron.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_profiles.py`
- `/Users/davec/.hermes/hermes-agent/tests/gateway/test_gateway_shutdown.py`

_Importance: 5 · Confidence: 1_
