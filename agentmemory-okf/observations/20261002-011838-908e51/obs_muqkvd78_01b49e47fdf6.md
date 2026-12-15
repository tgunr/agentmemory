---
type: Error
title: Skill management write failure
description: Attempted to write documentation to the 'kanban' skill
resource: agentmemory://observation/obs_muqkvd78_01b49e47fdf6
tags: ["skill management", "autonomous curation", "kanban orchestration", "error"]
timestamp: 2026-10-02T06:24:16.529805+00:00
source: agentmemory
session_id: 20261002_011838_908e51
importance: 5
confidence: 1
---
# Summary

An attempt was made to write documentation regarding the 'triage' column logic (Specify vs. Decompose) into the kanban skill. The operation was rejected by the system because the skill is user-owned and hasn't been adopted by the curator.

## Facts
- The operation `write_file` was attempted via `skill_manage` for the 'kanban' skill.
- The write failed because the 'kanban' skill is not curator-managed (created_by=None).
- Autonomous curation is prohibited for user-owned skills.
- The error suggests running `hermes curator adopt kanban` to enable curation.

## Concepts
- skill management
- autonomous curation
- kanban orchestration

## Files
- `kanban/triage_logic.md`

_Importance: 5 · Confidence: 1_
