---
type: Search
title: Search for "Iteration budget exhausted" in hermes-agent repo
description: Content search with 4 lines context, limit 20; 32 matches found (results truncated)
resource: agentmemory://observation/obs_muqibuj9_4ca7f7a2780d
tags: ["iteration budget", "budget exhaustion", "turn lifecycle", "kanban task failure recording", "agent loop control", "search"]
timestamp: 2026-10-02T05:13:06.643309+00:00
source: agentmemory
session_id: 20261001_235916_a57f67
importance: 4
confidence: 1
---
# Summary

A search for the "Iteration budget exhausted" message located the budget-exhaustion handling across two files. In agent/turn_iteration_prep.py, the turn-prep logic consumes the iteration budget, records exit reason "budget_exhausted", prints a diagnostic warning, and breaks the loop. In agent/turn_finalizer.py, the same condition is recorded as a kanban task failure with outcome "timed_out" and the claim released, showing how budget exhaustion propagates from turn control to task tracking.

## Facts
- Search path: /Users/davec/.hermes/hermes-agent, pattern "Iteration budget exhausted", output_mode content, context 4, limit 20; total_count 32, results truncated (use offset=20 for more)
- agent/turn_iteration_prep.py lines 392-398: checks agent._budget_grace_call (set False in that branch), else calls agent.iteration_budget.consume(); on failure sets _turn_exit_reason = "budget_exhausted"
- turn_iteration_prep.py line 396: unless agent.quiet_mode, calls agent._safe_print with "⚠️  Iteration budget exhausted ({used}/{max_total} iterations used)" with diagnostic=True
- turn_iteration_prep.py line 397: returns _verdict("break") on exhaustion; line 398 returns _verdict("fallthrough") otherwise
- agent/turn_finalizer.py lines 66-74: calls _kbd._record_task_failure(_conn, kanban_task, error="Iteration budget exhausted ({api_call_count}/{max_iterations}) — task could not complete within the allowed iterations", outcome="timed_out", release_claim=True)
- agent/turn_finalizer.py line 147: preserved_verification_fallback = True appears later in the file

## Concepts
- iteration budget
- budget exhaustion
- turn lifecycle
- kanban task failure recording
- agent loop control

## Files
- `/Users/davec/.hermes/hermes-agent/agent/turn_iteration_prep.py`
- `/Users/davec/.hermes/hermes-agent/agent/turn_finalizer.py`

_Importance: 4 · Confidence: 1_
