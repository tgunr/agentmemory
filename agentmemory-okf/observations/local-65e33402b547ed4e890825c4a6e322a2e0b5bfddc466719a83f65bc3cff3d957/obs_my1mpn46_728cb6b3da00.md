---
type: Observation
title: pa next_action query returned zero candidates
description: Cron task a9b330e497a5 queried next actions; API returned empty result set
resource: agentmemory://observation/obs_my1mpn46_728cb6b3da00
tags: ["Hermes Kanban", "cron scheduling", "next_action query", "task queue empty result", "observation"]
timestamp: 2026-12-24T14:00:23.622934+00:00
source: agentmemory
session_id: local-65e33402b547ed4e890825c4a6e322a2e0b5bfddc466719a83f65bc3cff3d957
importance: 2
confidence: 1
---
# Summary

A scheduled cron job invoked the pa tool's next_action query and received an empty candidate list with all exclusion counters at zero. This indicates no actionable tasks were available for that run, so the workflow likely had nothing to process on this cycle.

## Facts
- Tool call to "pa" with operation "next_action" succeeded in 6 ms with status ok and no error
- Response candidates array was empty; count 0 and total 0
- Exclusion counters were all zero: excluded_completed 0, excluded_terminal_unlinked 0, excluded_closed_loops 0, excluded_radar_upcoming 0
- Pagination was limit 8, offset 0, truncated false, next_offset null
- owner_timezone reported as UTC
- commitment_authority reported as "native Hermes Kanban; unknown when readback is unavailable"
- Task id: cron:a9b330e497a5:01d4636e30f749d3ac11239ead670255

## Concepts
- Hermes Kanban
- cron scheduling
- next_action query
- task queue empty result

_Importance: 2 · Confidence: 1_
