---
type: Error
title: kanban_complete failed for t_78016498: unknown id, stale run, or terminal
description: Verification task completion rejected after C1–C4 pass and C5 partial-fail
resource: agentmemory://observation/obs_muqj86vh_0afb37e732f4
tags: ["kanban task completion", "stale run error", "task lifecycle state", "verification verdicts", "provenance clobber bug", "error"]
timestamp: 2026-10-02T05:38:15.627151+00:00
source: agentmemory
session_id: 20261002_002841_3b850e
importance: 7
confidence: 1
---
# Summary

The agent attempted to mark verification task t_78016498 complete with verdicts (C1–C4 pass, C5 partial-fail) and a linked follow-up fix card t_9d07b2ef for a provenance-clobber bug in _refresh_scan_feedback. The kanban_complete call was rejected with an error citing an unknown id, stale run, or already-terminal state. The completion state and existence of the created fix card must be re-verified before retrying or proceeding.

## Facts
- Call was kanban_complete on task_id t_78016498.
- Summary reported: C1-C4 pass (full verdicts and evidence in card comment); C5 partial — real provenance-clobber bug found in _refresh_scan_feedback.
- metadata.verdicts: c1 pass, c2 pass, c3 pass, c4 pass, c5 partial-fail.
- metadata.c5_fix_card: t_9d07b2ef (created, assignee default, gated on this task); created_cards lists t_9d07b2ef.
- Error returned: "could not complete t_78016498 (unknown id, stale run, or already terminal)".
- Uncertain whether the created follow-up card t_9d07b2ef was persisted, since the overall call errored.

## Concepts
- kanban task completion
- stale run error
- task lifecycle state
- verification verdicts
- provenance clobber bug

_Importance: 7 · Confidence: 1_
