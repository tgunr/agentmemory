---
type: CommandRun
title: Searched fork/branch session code and prompt cache behavior
description: Ran grep in ~/.hermes/hermes-agent for fork_session, branch_session, prompt build on fork, and quick_commands reload
resource: agentmemory://observation/obs_muweul7o_5c4c512dd827
tags: ["fork session", "branch session", "prompt cache parity", "quick_commands", "commandrun"]
timestamp: 2026-10-06T08:22:19.615013+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 4
confidence: 1
---
# Summary

Explored the codebase to locate session fork/branch implementations and how prompt caching behaves on fork. Found /branch handling in cli_commands_mixin.py and build_cache_parity_fork in background_review.py, which builds a detached agent fork sharing the parent's warmed prompt cache. quick_commands reload logic appears only in test files, not production code.

## Facts
- Command ran in ~/.hermes/hermes-agent
- fork/branch references found in hermes_state_sessions.py, hermes_cli/cli_commands_mixin.py, and agent/background_review.py plus many tests
- /branch [name] at cli_commands_mixin.py:1379 forks current session into independent copy; live conversation and prompt cache are never touched
- build_cache_parity_fork at agent/background_review.py:963 constructs detached AIAgent fork with warm prompt-cache parity; forks inherit parent's cached system prompt
- quick_commands load/cache/read references found only in tests (test_skill_collision_visibility.py, test_command_description_fidelity.py, test_config.py)

## Concepts
- fork session
- branch session
- prompt cache parity
- quick_commands

## Files
- `~/.hermes/hermes-agent/hermes_state_sessions.py`
- `~/.hermes/hermes-agent/hermes_cli/cli_commands_mixin.py`
- `~/.hermes/hermes-agent/agent/background_review.py`
- `~/.hermes/hermes-agent/tests/hermes_cli/test_skill_collision_visibility.py`
- `~/.hermes/hermes-agent/tests/tui_gateway/test_command_description_fidelity.py`
- `~/.hermes/hermes-agent/tests/gateway/test_config.py`

_Importance: 4 · Confidence: 1_
