---
type: CommandRun
title: pa next_action returned no candidates
description: Hermes Kanban task query via pa tool returned empty result set
resource: agentmemory://observation/obs_mxyrv8mg_8158f6ec1575
tags: ["Hermes Kanban", "next_action", "task scheduling", "commandrun"]
timestamp: 2026-12-22T14:01:24.328152+00:00
source: agentmemory
session_id: local-c1f22274debcec736bdf374a5a4276d53f2cd20f58f521b8af2e4929f86e1ec7
importance: 2
confidence: 1
---
# Summary

The pa tool was invoked to fetch the next actionable item from a Hermes Kanban board with a limit of 20. The query completed successfully in 43ms but returned zero candidates and zero total items, indicating no pending actions were available at query time.

## Facts
- Tool "pa" executed operation "next_action" with limit 20
- Duration 43ms, status ok, no errors
- Result: 0 candidates, count 0, total 0, all exclusion counts 0
- Owner timezone UTC, commitment authority: native Hermes Kanban; unknown when readback is unavailable
- Task ID: cron:a9b330e497a5:4ae629df52b5422490ae4cb89ddef314

## Concepts
- Hermes Kanban
- next_action
- task scheduling

_Importance: 2 · Confidence: 1_
