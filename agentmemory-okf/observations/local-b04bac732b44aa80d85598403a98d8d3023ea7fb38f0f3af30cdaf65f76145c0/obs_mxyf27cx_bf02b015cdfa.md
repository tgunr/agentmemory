---
type: Search
title: Search for "from inside the gateway process" self-target guard
description: Searched pattern across /home/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_mxyf27cx_bf02b015cdfa
tags: ["gateway self-protection guard", "self-targeting command refusal", "search"]
timestamp: 2026-12-22T08:02:54.273380+00:00
source: agentmemory
session_id: local-b04bac732b44aa80d85598403a98d8d3023ea7fb38f0f3af30cdaf65f76145c0
importance: 6
confidence: 1
---
# Summary

A file search for "from inside the gateway process" located self-protection guard code that prevents stop/restart/uninstall operations targeting the gateway from within itself. The guard spans gateway.py, terminal_tool_guards.py, and related tests, indicating an architectural safety feature against self-targeting destructive commands.

## Facts
- Search found 4 matches in 3 files under /home/davec/.hermes/hermes-agent
- hermes_cli/gateway.py line 4816: docstring "Refuse self-targeting stop/restart/uninstall from inside the gateway process (#92560)"
- hermes_cli/gateway.py line 4820: raises error "Refusing to {verb} the gateway from inside the gateway process"
- tools/terminal_tool_guards.py line 646: guard references uninstalling the gateway from inside the gateway process
- tests/hermes_cli/test_gateway_service_choice.py line 540: test expects gateway service choice unit stays enabled and refuses like uninstall from inside gateway

## Concepts
- gateway self-protection guard
- self-targeting command refusal

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/gateway.py`
- `/home/davec/.hermes/hermes-agent/tools/terminal_tool_guards.py`
- `/home/davec/.hermes/hermes-agent/tests/hermes_cli/test_gateway_service_choice.py`

_Importance: 6 · Confidence: 1_
