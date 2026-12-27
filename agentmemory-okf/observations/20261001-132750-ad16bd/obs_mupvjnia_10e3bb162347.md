---
type: FileRead
title: Read kanban decomposition routing/promotion logic
description: Inspected hermes_cli/kanban_decompose.py lines 184–260 in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_mupvjnia_10e3bb162347
tags: ["Python dataclass", "kanban task decomposition", "assignee normalization / routing fallback", "config read-only loading", "triage task promotion (specify_triage_task)", "fileread"]
timestamp: 2026-10-01T18:35:19.614469+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 2
confidence: 1
---
# Summary

The tool read a section of the kanban task-decomposition module to understand how subtasks are routed and promoted from triage. The code enforces config-driven assignee defaults and validates LLM-generated child tasks before promotion. This matters for predicting decomposition behavior and later editing the module safely.

## Facts
- _normalize_assignee_choice(assignee, *, default_assignee, valid_names) returns default_assignee when assignee is not a non-empty string or is not in valid_names, so promoted work is never left unassigned.
- _Routing is a dataclass with orchestrator, default_assignee, auto_promote, roster, and valid_names fields, described as config-derived routing context for one decomposition.
- _load_routing(root_assignee=None) loads config via hermes_cli.config.load_config_readonly(), falling back to an empty dict on exception (decompose_task promises ok=False, never a raise, on config trouble); reads kanban.auto_promote_children defaulting to True and resolves orchestrator/default_assignee via _resolve_profile_from_cfg with fallback to root_assignee.
- _apply_single implements fanout=false: calls _title_body(parsed), assigns _normalize_assignee_choice(parsed.get("assignee")) only when task.assignee is empty, then calls kb.specify_triage_task(conn, task.id, title, body, assignee, author) inside kbc.connect_closing(); returns DecomposeOutcome with ok=False and reason "task moved out of triage before promotion" if the task is no longer in triage.
- _clean_children validates the LLM's tasks list entry by entry, rejecting non-dict entries ("tasks[i] is not an object") and missing/empty titles ("tasks[i].title is missing or empty"), normalizes each assignee (never assignee=None), and logs when an unknown assignee is routed to default_assignee.

## Concepts
- Python dataclass
- kanban task decomposition
- assignee normalization / routing fallback
- config read-only loading
- triage task promotion (specify_triage_task)

## Files
- `~/.hermes/hermes-agent/hermes_cli/kanban_decompose.py`

_Importance: 2 · Confidence: 1_
