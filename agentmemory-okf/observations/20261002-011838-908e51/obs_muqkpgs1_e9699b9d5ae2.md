---
type: Search
title: Search for task decomposition patterns in Hermes CLI
description: Searched hermes_cli directory for triage_specifier, _decomp, decompose patterns
resource: agentmemory://observation/obs_muqkpgs1_e9699b9d5ae2
tags: ["task decomposition", "kanban CLI", "dependency graph cycle detection", "triage task decomposition", "search"]
timestamp: 2026-10-02T06:19:41.230974+00:00
source: agentmemory
session_id: 20261002_011838_908e51
importance: 5
confidence: 1
---
# Summary

Searched the Hermes CLI codebase for task decomposition related code. Found that console_engine.py lists kanban decompose as unavailable in the console, while kanban_db_graph.py implements the core decompose_triage_task function that creates child tasks from a triage task, validates dependency graphs for cycles, and prevents re-decomposition via event tracking. This is central to the kanban task decomposition feature.

## Facts
- Search path: /Users/davec/.hermes/hermes-agent/hermes_cli
- Patterns searched: triage_specifier|_decomp|decompose
- Total matches: 217 (results truncated at 40)
- console_engine.py lines 367-373: kanban subcommands (daemon, dispatcher, swarm, decompose, specify, gc) marked as unavailable in Hermes Console
- kanban_db_graph.py line 90: decompose_triage_task function decomposes triage tasks into child tasks with dependency graph
- kanban_db_graph.py lines 86-87: raises ValueError on cyclic dependency in decomposed children list
- kanban_db_graph.py line 126: checks for existing 'decomposed' task_event to prevent re-decomposition
- decompose_triage_task is atomic: malformed entries abort fan-out

## Concepts
- task decomposition
- kanban CLI
- dependency graph cycle detection
- triage task decomposition

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/console_engine.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_graph.py`

_Importance: 5 · Confidence: 1_
