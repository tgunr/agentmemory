---
type: Search
title: Search quota-wall handling in hermes-agent
description: Grep for quota-wall and rate-limited requeue messages in Python files
resource: agentmemory://observation/obs_mupvbcc7_c3b98cf3fbd0
tags: ["quota wall", "rate-limited worker requeue", "subprocess exit handling", "failure accounting", "worktree duplication", "search"]
timestamp: 2026-10-01T18:28:51.893683+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

A repository search located the quota-wall handling logic and its associated test, confirming that rate-limited worker exits are requeued without being counted as failures. The search also revealed a duplicate implementation inside a .kilo worktree, which may be stale or branch-specific and should be checked before editing.

## Facts
- The command ran in /Users/davec/.hermes/hermes-agent and searched *.py files for "quota wall" and "rate-limited (quota wall)".
- The exact runtime message is in hermes_cli/kanban_db_dispatch.py:1102: "pid {pid} exited rate-limited (quota wall) — requeued without counting a failure".
- The matching test assertion is in tests/hermes_cli/test_kanban_db.py:458, expecting ("pid 1 exited rate-limited (quota wall) — requeued", tid).
- A duplicated implementation and test exist in .kilo/worktrees/foil-mailman/hermes_cli/kanban_db.py:8957 and .kilo/worktrees/foil-mailman/tests/hermes_cli/test_kanban_db.py:356, indicating a possible stale worktree copy.
- Other files matching "quota wall" include tools/delegate_tool_child_run.py and tests/tools/test_delegate.py.

## Concepts
- quota wall
- rate-limited worker requeue
- subprocess exit handling
- failure accounting
- worktree duplication

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`
- `/Users/davec/.hermes/hermes-agent/tests/hermes_cli/test_kanban_db.py`
- `/Users/davec/.hermes/hermes-agent/.kilo/worktrees/foil-mailman/hermes_cli/kanban_db.py`
- `/Users/davec/.hermes/hermes-agent/.kilo/worktrees/foil-mailman/tests/hermes_cli/test_kanban_db.py`
- `/Users/davec/.hermes/hermes-agent/tools/delegate_tool_child_run.py`
- `/Users/davec/.hermes/hermes-agent/tests/tools/test_delegate.py`

_Importance: 4 · Confidence: 1_
