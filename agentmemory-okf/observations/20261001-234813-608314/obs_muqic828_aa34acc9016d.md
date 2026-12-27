---
type: file_edit
title: Patched kanban-orchestrator skill with blocked-card triage guidance
description: Inserted "Triage a blocked card before re-dispatching it" section before hallucination-warnings text
resource: agentmemory://observation/obs_muqic828_aa34acc9016d
tags: ["kanban orchestration", "blocked card triage", "workspace_path verification", "test evidence vs green suite", "file_edit"]
timestamp: 2026-10-02T05:13:24.174272+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 6
confidence: 1
---
# Summary

A new triage checklist was inserted into the kanban-orchestrator skill to prevent blindly re-dispatching blocked cards. It codifies six pre-flight checks (test coverage of actual deliverables, end-to-end exercise, workspace_path verification, checkpointing uncommitted work, scope splitting with mutation testing, and budget discipline) aimed at stopping repeated failures at the same cost.

## Facts
- Skill "kanban-orchestrator" patched successfully via skill_manage
- Added section titled "Triage a blocked card before re-dispatching it" with 6 bullet-point rules
- Rules cover: green tests are not evidence criteria are met; exercise the deliverable end-to-end; verify workspace_path matches the checkout branch; commit uncommitted work before editing; split unrelated scope and prove tests bite; raise budget only after cause is fixed
- Patch anchored on existing text "Hallucination warnings appear on tasks where a worker's"

## Concepts
- kanban orchestration
- blocked card triage
- workspace_path verification
- test evidence vs green suite

## Files
- `kanban-orchestrator (skill)`

_Importance: 6 · Confidence: 1_
