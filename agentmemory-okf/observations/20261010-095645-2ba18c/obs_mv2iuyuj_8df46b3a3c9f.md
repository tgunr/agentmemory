---
type: Search
title: Located JevCompactor implementation and usage across evals
description: Search for jev_arm imports, JevCompactor, openrouter_asker, and fit_state in Python files
resource: agentmemory://observation/obs_mv2iuyuj_8df46b3a3c9f
tags: ["conversation compaction", "JevCompactor", "JevOptions", "fit_state", "openrouter_asker", "tool call retention", "evals harness", "fake_asker", "search"]
timestamp: 2026-10-10T15:01:12.807921+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 6
confidence: 1
---
# Summary

The search identified the central JevCompactor module and its consumers in the Hermes-agent evaluation harness. It shows that compaction behavior is configurable through JevOptions, injected askers such as fake_asker, and a state-fitting function that processes tool calls. This establishes the key components and integration points for understanding or modifying Jev-based compaction.

## Facts
- Search covered /Users/davec/.hermes/hermes-agent with glob *.py and pattern matching jev_arm imports, JevCompactor, openrouter_asker, and fit_state; 14 matches total.
- evals/compaction/jev_arm.py defines fit_state at line 222 with signature fit_state(messages, calls: list[ToolCall], opt: JevOptions) -> dict[str, Any], openrouter_asker at line 424, and class JevCompactor at line 448.
- JevCompactor initializes self.asker = asker or openrouter_asker() at line 453 and calls fitted = fit_state(messages, calls, opt) at line 524.
- jev_arm.py exports JevCompactor, JevOptions, JevUsage, apply_decisions, batch_calls, collect_tool_calls, decide_call, estimate_tokens, fake_asker, fit_state, openrouter_asker, and questions_for around lines 559-560.
- evals/compaction/scripts/jev_cycles.py imports JevCompactor, JevOptions, and collect_tool_calls from evals.compaction.jev_arm at line 17 and constructs JevCompactor(options=JevOptions()) at line 37.
- evals/compaction/runner.py performs a local import of JevCompactor and JevOptions at line 299 and constructs JevCompactor(options=JevOptions(**(spec.get("jev") or {}))) at line 301.
- tests/evals/test_compaction_jev_arm.py imports JevCompactor, JevOptions, fake_asker, and message_text from evals.compaction.jev_arm at line 10; line 22 uses JevCompactor(asker=fake_asker(keep_call=0.2, keep_result=0.1)), and line 37 uses JevCompactor(asker=fake_asker(keep_call=0.9, keep_result=0.1), options=JevOptions(truncate_head_chars=50)).

## Concepts
- conversation compaction
- JevCompactor
- JevOptions
- fit_state
- openrouter_asker
- tool call retention
- evals harness
- fake_asker

## Files
- `/Users/davec/.hermes/hermes-agent/evals/compaction/jev_arm.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/scripts/jev_cycles.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/runner.py`
- `/Users/davec/.hermes/hermes-agent/tests/evals/test_compaction_jev_arm.py`

_Importance: 6 · Confidence: 1_
