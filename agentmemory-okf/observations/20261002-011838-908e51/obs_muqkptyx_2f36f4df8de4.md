---
type: FileRead
title: Read Kanban triage specifier module
description: Inspected hermes_cli/kanban_specify.py, the module that expands one-line triage tasks into executable specs.
resource: agentmemory://observation/obs_muqkptyx_2f36f4df8de4
tags: ["Kanban triage", "auxiliary LLM", "spec generation", "lenient JSON parsing", "Hermes CLI", "fileread"]
timestamp: 2026-10-02T06:19:58.326670+00:00
source: agentmemory
session_id: 20261002_011838_908e51
importance: 2
confidence: 1
---
# Summary

The agent read kanban_specify.py, the Kanban triage specifier module. It shows how a one-line triage idea is expanded by an auxiliary LLM into a structured spec and moved from Triage to todo. The implementation favors lenient parsing and skip-on-empty-config resilience.

## Facts
- Module implements hermes kanban specify with task_id or --all, using an auxiliary LLM to produce a tightened title and concrete body for a Triage task.
- It transitions a Triage task to todo via kanban_db.specify_triage_task.
- It mirrors the hermes_cli/goals.py aux-client pattern, skips on empty config rather than crashing, makes a single attempt with no retry loop, and does not request JSON mode.
- Token limit constant HERMES_KANBAN_SPECIFY_MAX_TOKENS defaults to 6000 with a floor of 1500.
- Expected JSON has title imperative and max 80 chars plus body with Goal, Approach, Acceptance criteria, and optional Out of scope sections.
- _extract_json_blob strips code fences and takes the first opening brace to the last closing brace, falling back to the whole reply as body on malformed JSON.
- SpecifyOutcome dataclass fields are task_id, ok, reason, and new_title.

## Concepts
- Kanban triage
- auxiliary LLM
- spec generation
- lenient JSON parsing
- Hermes CLI

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_specify.py`

_Importance: 2 · Confidence: 1_
