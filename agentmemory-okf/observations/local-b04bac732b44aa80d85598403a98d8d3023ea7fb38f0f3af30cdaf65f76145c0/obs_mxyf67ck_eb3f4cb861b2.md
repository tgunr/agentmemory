---
type: CommandRun
title: Grep for restart logic across hermes-agent tui_gateway
description: Searched methods_*.py, server.py, server_requests.py for restart references
resource: agentmemory://observation/obs_mxyf67ck_eb3f4cb861b2
tags: ["preview.restart", "gateway restart", "agent build recovery", "READY_WAIT_S", "commandrun"]
timestamp: 2026-12-22T08:06:00.884807+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 4
confidence: 1
---
# Summary

A terminal grep located restart-related code paths across the hermes-agent tui_gateway package. The preview.restart method (methods_prompt.py:1370) spawns a hidden restart agent with dedicated prompt, history, and callback helpers; failed agent build recovery goes through _restart_completed_failed_agent_build, and gateway startup/restart waits are bounded by READY_WAIT_S.

## Facts
- Command: grep -rn "restart" on tui_gateway Python files, filtered out restart_when/restartable, head -30
- preview.restart method defined at methods_prompt.py:1370
- _preview_restart_prompt helper at methods_prompt.py:1567; callbacks and progress events nearby
- _restart_completed_failed_agent_build invoked in methods_config_set.py:196 and methods_prompt.py:1018
- READY_WAIT_S bounds wait for starting/restarting gateway in methods_groups_forward.py:46 and :81
- onboarding_restart used as end_reason in _close_session_by_id at methods_onboarding.py:337

## Concepts
- preview.restart
- gateway restart
- agent build recovery
- READY_WAIT_S

## Files
- `/home/davec/.hermes/hermes-agent/tui_gateway/methods_complete.py`
- `/home/davec/.hermes/hermes-agent/tui_gateway/methods_config.py`
- `/home/davec/.hermes/hermes-agent/tui_gateway/methods_config_set.py`
- `/home/davec/.hermes/hermes-agent/tui_gateway/methods_groups_forward.py`
- `/home/davec/.hermes/hermes-agent/tui_gateway/methods_onboarding.py`
- `/home/davec/.hermes/hermes-agent/tui_gateway/methods_prompt.py`
- `/home/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/home/davec/.hermes/hermes-agent/tui_gateway/server_requests.py`

_Importance: 4 · Confidence: 1_
