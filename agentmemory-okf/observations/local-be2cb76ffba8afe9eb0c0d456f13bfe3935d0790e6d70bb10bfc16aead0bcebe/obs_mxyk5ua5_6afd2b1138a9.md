---
type: CommandRun
title: Read kanban dispatcher lane-spawn logic
description: Inspected hermes_cli/kanban_db_dispatch.py lines 1860-1935 for task dispatch behavior
resource: agentmemory://observation/obs_mxyk5ua5_6afd2b1138a9
tags: ["Hermes kanban task dispatch", "respawn guard", "per-profile concurrency cap", "SQLite task events", "dry_run dispatch", "commandrun"]
timestamp: 2026-12-22T10:25:42.029647+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 3
confidence: 1
---
# Summary

The inspection clarified how the Hermes kanban dispatcher decides whether a lane task can spawn, including profile validity, per-profile limits, respawn protection, and default assignment. These paths explain why tasks can remain ready or appear stuck and where telemetry events are emitted.

## Facts
- Command ran sed on /home/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py lines 1860-1935 and returned success in about 144 ms.
- The inspected code defines _dispatch_lane_task to guard, claim, resolve the workspace, and spawn one ready/review row; it returns whether a spawn slot was consumed, including dry_run.
- Non-profile assignees are skipped into skipped_nonspawnable because hermes -p would fail; a skipped_nonspawnable event is written only when the latest task event differs to avoid per-tick spam.
- Per-profile caps skip tasks when per_profile_running for the assignee is at or above per_profile_cap and record them in skipped_per_profile_capped.
- check_respawn_guard supplies a reason that is recorded in respawn_guarded; kanban.default_assignee can assign an unassigned ready task and proceed when an operator fallback exists.
- Dispatch tick firing is placed outside the critical section after WAL checkpoint/lock release so slow subscribers do not stall sibling dispatchers.

## Concepts
- Hermes kanban task dispatch
- respawn guard
- per-profile concurrency cap
- SQLite task events
- dry_run dispatch

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 3 · Confidence: 1_
