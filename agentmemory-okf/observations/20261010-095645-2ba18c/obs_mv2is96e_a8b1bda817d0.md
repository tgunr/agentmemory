---
type: Search
title: Searched Python codebase for decision-related terms
description: Searched *.py in /Users/davec/.hermes/hermes-agent for Decisions|decisions_url|OPENROUTER_DECISIONS|questions
resource: agentmemory://observation/obs_mv2is96e_a8b1bda817d0
tags: ["clarify tool question flow", "side questions /btw", "micro compaction open questions", "OPENROUTER_DECISIONS", "search"]
timestamp: 2026-10-10T14:59:06.224783+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 5
confidence: 1
---
# Summary

Searched the Hermes agent codebase for decision-related identifiers but found only usage of "questions" across 30 Python files. The clarify tool question/answer contract is the dominant pattern, implemented across gateway, agent, and TUI layers. No decision storage URL or OpenRouter decisions configuration was found.

## Facts
- Search found 30 total matches across Python files
- Only the term "questions" produced matches; "Decisions", "decisions_url", and "OPENROUTER_DECISIONS" produced no hits
- Clarify tool question flow spans agent_callbacks.py line 170, server_requests.py lines 44-56, server.py lines 1418-1426, run_turn_runner.py lines 1348-1357, inline_tool_executors.py line 251
- Side question module exists at agent/side_question.py for /btw command
- Memento flashcards script memento_cards.py uses --questions argument at lines 102, 104, 115, 306
- Micro compaction references "open questions" at micro_compaction.py lines 100, 103

## Concepts
- clarify tool question flow
- side questions /btw
- micro compaction open questions
- OPENROUTER_DECISIONS

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/server.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/agent_callbacks.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/server_requests.py`
- `/Users/davec/.hermes/hermes-agent/gateway/run_turn_runner.py`
- `/Users/davec/.hermes/hermes-agent/agent/inline_tool_executors.py`
- `/Users/davec/.hermes/hermes-agent/agent/side_question.py`
- `/Users/davec/.hermes/hermes-agent/agent/micro_compaction.py`
- `/Users/davec/.hermes/hermes-agent/optional-skills/productivity/memento-flashcards/scripts/memento_cards.py`

_Importance: 5 · Confidence: 1_
