---
type: Search
title: Search for iteration budget / max_runtime_seconds references
description: Grep across hermes-agent repo for budget-related config keys
resource: agentmemory://observation/obs_muqibovo_2c461cdee99f
tags: ["iteration budget", "max_runtime_seconds", "max_iterations", "i18n locale strings", "agent delegation limits", "search"]
timestamp: 2026-10-02T05:12:59.313448+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 3
confidence: 1
---
# Summary

Located every reference to runtime/iteration budgets in the hermes-agent codebase. The logic lives in the SWE runner, delegation/kanban tools, and TUI gateway callbacks, with the "Iteration budget exhausted" string translated across 9 locale files.

## Facts
- Search pattern: max_runtime_seconds|max_iterations|Iteration budget exhausted
- Path searched: /Users/davec/.hermes/hermes-agent
- 15 files matched (limit 15, files_only mode); 3 of them are locale YAML files
- Non-locale matches: mini_swe_runner.py, tools/kanban_tools.py, tools/delegate_tool.py, tools/kanban_tools_schemas.py, tui_gateway/prompt_turn.py, tui_gateway/agent_callbacks.py
- Locale matches: af, ar, de, es, fr, ga, ko, ru, zh-hant .yaml files (i18n strings for the budget-exhausted message)

## Concepts
- iteration budget
- max_runtime_seconds
- max_iterations
- i18n locale strings
- agent delegation limits

## Files
- `/Users/davec/.hermes/hermes-agent/mini_swe_runner.py`
- `/Users/davec/.hermes/hermes-agent/tools/kanban_tools.py`
- `/Users/davec/.hermes/hermes-agent/tools/kanban_tools_schemas.py`
- `/Users/davec/.hermes/hermes-agent/tools/delegate_tool.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/prompt_turn.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/agent_callbacks.py`
- `/Users/davec/.hermes/hermes-agent/locales/af.yaml`
- `/Users/davec/.hermes/hermes-agent/locales/ar.yaml`
- `/Users/davec/.hermes/hermes-agent/locales/de.yaml`
- `/Users/davec/.hermes/hermes-agent/locales/es.yaml`
- `/Users/davec/.hermes/hermes-agent/locales/fr.yaml`
- `/Users/davec/.hermes/hermes-agent/locales/ga.yaml`
- `/Users/davec/.hermes/hermes-agent/locales/ko.yaml`
- `/Users/davec/.hermes/hermes-agent/locales/ru.yaml`
- `/Users/davec/.hermes/hermes-agent/locales/zh-hant.yaml`

_Importance: 3 · Confidence: 1_
