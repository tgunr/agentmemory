---
type: discovery
title: Skill Discovery: personal-assistant:cos-daily
description: Inspecting the Chief of Staff daily recommendation skill
resource: agentmemory://observation/obs_mxojbhio_70ca778bf7cc
tags: ["Chief of Staff mode", "skill-based orchestration", "evidence-backed recommendations", "personal-assistant", "discovery"]
timestamp: 2026-12-15T10:04:24.048952+00:00
source: agentmemory
session_id: local-184d5dddc0b4e340f3bafa84b3a5301eb01e55587dfaebfcb62d4038494ca417
importance: 5
confidence: 1
---
# Summary

The agent inspected the definition of the `cos-daily` skill within the `personal-assistant` plugin. This skill is designed to provide high-leverage daily recommendations based on user priorities, outstanding actions, and recent notes.

## Facts
- Skill name: personal-assistant:cos-daily
- Purpose: Offers one evidence-backed next action per day in Chief of Staff mode.
- Logic requires reading `references/recommendation-state.md` before making offers.
- Core workflow involves checking outstanding work via `pa(operation="next_action")` and reviewing user priorities in `USER.md`.
- Output must include: What, Why now, Benefit, Exact next action, and a "How to say no" instruction.
- Requires Chief of Staff mode to be active (`/pa mode chief-of-staff on`).

## Concepts
- Chief of Staff mode
- skill-based orchestration
- evidence-backed recommendations
- personal-assistant

## Files
- `references/recommendation-state.md`
- `USER.md`

_Importance: 5 · Confidence: 1_
