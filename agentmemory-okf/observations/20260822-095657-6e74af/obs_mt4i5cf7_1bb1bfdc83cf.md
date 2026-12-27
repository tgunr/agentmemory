---
type: Search
title: Search for classify/route/optimize patterns in cli.py
description: Searched /Users/davec/.hermes/hermes-agent/cli.py for optimize|classify|route
resource: agentmemory://observation/obs_mt4i5cf7_1bb1bfdc83cf
tags: ["agent route classification", "cli.py routing architecture", "OpenRouter Pareto router", "route_identity module", "search"]
timestamp: 2026-08-22T14:57:25.024893+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 5
confidence: 1
---
# Summary

Searched cli.py for classify, route, and optimize patterns to understand how the CLI handles agent routing and classification. Found 40 matches spanning parallel classification logic, Rich output routing, OpenRouter provider routing, and turn agent route resolution, indicating cli.py is the central hub for routing decisions in the Hermes CLI.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/cli.py
- Pattern: optimize|classify|route, limit 40, output_mode content
- Total matches: 40
- Lines 2697-2760: Phase 2 parallel classification via _classify function with read-only git queries
- Line 4636: Rich rendered ANSI output routed through _cprint
- Line 5001: Provider parameter accepts auto/openrouter/nous/openai-codex/zai/kimi-coding/minimax/minimax-cn
- Lines 5345-5355: OpenRouter Pareto Code router coding-score floor knob (0.0-1.0)
- Line 5367: self._active_agent_route_signature = None
- Line 8704: route dict constructed with gateway_runtime key
- Line 10959: imports should_clear_context_pin from hermes_cli.route_identity
- Line 16125: turn_route = self._resolve_turn_agent_config(message)

## Concepts
- agent route classification
- cli.py routing architecture
- OpenRouter Pareto router
- route_identity module

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 5 · Confidence: 1_
