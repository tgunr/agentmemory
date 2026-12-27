---
type: FileRead
title: Read kanban_decompose.py prompt template and parsing helpers
description: Lines 40-115 of hermes_cli/kanban_decompose.py
resource: agentmemory://observation/obs_mupvwbwc_8b5c5db982fb
tags: ["task decomposition", "LLM prompt template", "JSON output contract", "dependency graph", "kanban", "fileread"]
timestamp: 2026-10-01T18:45:11.095559+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

The read reveals the prompt template and parsing helpers used by the kanban decomposer. It specifies the JSON contract for fan-out decomposition (parallel child tasks with index-based parent dependencies) and the single-task fallback, plus the user template and fence-stripping regex used to normalize model output.

## Facts
- File: ~/.hermes/hermes-agent/hermes_cli/kanban_decompose.py, lines 40-115
- Defines the LLM system prompt for decomposing a triage task into a small dependency graph of child tasks
- Decomposition output is a JSON object with fanout, rationale, and tasks (title, body, assignee, parents)
- parents are 0-based indices into the tasks list expressing data dependencies; tasks without parents run in parallel
- Rules: prefer parallelism, use 2-6 tasks, match assignees to profile descriptions, child bodies must be self-contained
- Fallback when single unit of work: fanout false with tightened title, body, and assignee
- Output must be only the JSON object, no preamble or code fences
- _USER_TEMPLATE formats task_id, title, body, roster, and default_assignee into the user message
- _FENCE_RE regex strips leading/trailing markdown code fences from model output
- DecomposeOutcome dataclass declared at end of shown range

## Concepts
- task decomposition
- LLM prompt template
- JSON output contract
- dependency graph
- kanban

## Files
- `~/.hermes/hermes-agent/hermes_cli/kanban_decompose.py`

_Importance: 5 · Confidence: 1_
