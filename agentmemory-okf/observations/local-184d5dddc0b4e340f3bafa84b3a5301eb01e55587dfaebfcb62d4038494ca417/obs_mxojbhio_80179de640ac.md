---
type: discovery
title: Skill Discovery: personal-assistant:cos-kickoff
description: Exploring the Chief of Staff weekly kickoff skill documentation
resource: agentmemory://observation/obs_mxojbhio_80179de640ac
tags: ["Chief of Staff mode", "weekly closeout", "open loops", "skill orchestration", "productivity automation", "discovery"]
timestamp: 2026-12-15T10:04:24.048075+00:00
source: agentmemory
session_id: local-184d5dddc0b4e340f3bafa84b3a5301eb01e55587dfaebfcb62d4038494ca417
importance: 5
confidence: 1
---
# Summary

The system inspected the metadata and documentation for the 'cos-kickoff' skill. This skill is part of the personal-assistant plugin and is designed to orchestrate weekly planning by synthesizing previous closeout notes, user priorities, and open tasks into a single actionable focus.

## Facts
- Skill name: personal-assistant:cos-kickoff
- Purpose: Start the week in Chief of Staff mode by reading the last weekly closeout and setting one focus.
- Requires 'Chief of Staff' mode to be enabled via `/pa mode chief-of-staff on`.
- Workflow involves reading `references/recommendation-state.md` and the last closeout note (`cos:weekly:<ISO week>`).
- Uses `pa(operation="context", ...)` to retrieve action details and `pa(operation="next_action", ...)` for open loops.
- Must set exactly one focus based on priorities, carry-overs, and open loops.

## Concepts
- Chief of Staff mode
- weekly closeout
- open loops
- skill orchestration
- productivity automation

## Files
- `references/recommendation-state.md`
- `USER.md`

_Importance: 5 · Confidence: 1_
