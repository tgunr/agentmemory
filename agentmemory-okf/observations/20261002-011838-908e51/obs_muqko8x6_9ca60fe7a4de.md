---
type: FileRead
title: Kanban Orchestrator playbook retrieved via skill_view
description: references/kanban-orchestrator.md, skill name "kanban"
resource: agentmemory://observation/obs_muqko8x6_9ca60fe7a4de
tags: ["Kanban Orchestrator", "kanban_create fan-out pattern", "decompose don't execute", "KANBAN_GUIDANCE", "Hermes profiles", "route don't execute", "fileread"]
timestamp: 2026-10-02T06:18:44.391825+00:00
source: agentmemory
session_id: 20261002_011838_908e51
importance: 5
confidence: 1
---
# Summary

Read the kanban skill reference document that defines how an orchestrator should decompose work, route to specialist profiles, and create kanban tasks. The document emphasizes discovering available profiles before planning, using parents for dependencies instead of prose, and never executing implementation work directly. This establishes the operational model for orchestration in this Hermes setup.

## Facts
- Tool called: skill_view with file_path references/kanban-orchestrator.md and name kanban
- The document is the Kanban Orchestrator decomposition playbook for Hermes orchestrator profiles
- Core worker lifecycle including kanban_create fan-out pattern and "decompose, don't execute" rule is auto-injected via KANBAN_GUIDANCE system-prompt block
- Profiles are user-configured; no default specialist roster exists; dispatcher silently fails on unknown assignee names
- Step 0 requires discovering available profiles via hermes profile list, kanban_list, or asking the user
- Kanban tasks should be created when multiple specialists are needed, work must survive restart, human interjection is expected, parallel subtasks exist, review/iteration is expected, or audit trail matters
- Anti-temptation rules enforce route-don't-execute: never execute work yourself, create one card per independent lane, run independent lanes in parallel, link dependent work via parents parameter in kanban_create

## Concepts
- Kanban Orchestrator
- kanban_create fan-out pattern
- decompose don't execute
- KANBAN_GUIDANCE
- Hermes profiles
- route don't execute

## Files
- `references/kanban-orchestrator.md`

_Importance: 5 · Confidence: 1_
