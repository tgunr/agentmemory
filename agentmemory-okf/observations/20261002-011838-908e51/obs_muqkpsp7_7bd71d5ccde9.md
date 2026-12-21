---
type: FileRead
title: Read kanban decomposer module for Hermes CLI
description: /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_decompose.py
resource: agentmemory://observation/obs_muqkpsp7_7bd71d5ccde9
tags: ["kanban decomposer", "task graph decomposition", "hermes_cli", "aux LLM", "fileread"]
timestamp: 2026-10-02T06:19:56.680618+00:00
source: agentmemory
session_id: 20261002_011838_908e51
importance: 4
confidence: 1
---
# Summary

The agent read `kanban_decompose.py`, which implements the kanban decomposer for the Hermes Agent board. It fans a triage task out into a graph of concrete child tasks via an auxiliary LLM, then atomically creates and links the children under the root before flipping the root to todo. The module mirrors `kanban_specify` with lazy imports and lenient failure handling.

## Facts
- Module implements `hermes kanban decompose [task_id | --all]` and the gateway dispatcher's auto-decompose path.
- It reads the profile roster, asks an auxiliary LLM for a task graph in JSON, then atomically creates children, links them under the root, and flips the root triage -> todo.
- Imports helper functions from `kanban_specify`: `_call_aux`, `_extract_json_blob`, `_load_triage_task`, `_task_prompt_fields`, `_title_body`, and `_profile_author`.
- `fanout=false` collapses to `specify` behaviour (tighten + promote, no children), making decompose a strict superset of specify.
- Unknown assignees are rewritten to `default_assignee`; a child never ends up with `assignee=None`.
- The root stays alive as parent of every leaf child so it wakes back up when the graph completes.

## Concepts
- kanban decomposer
- task graph decomposition
- hermes_cli
- aux LLM

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_decompose.py`

_Importance: 4 · Confidence: 1_
