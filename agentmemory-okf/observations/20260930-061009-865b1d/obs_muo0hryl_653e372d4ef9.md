---
type: task
title: Kanban task t_d7ec1037: integrate session gateway, profile, and project context
description: Task t_d7ec1037 is running in workspace /Users/davec/Work/spotlights/DXF
resource: agentmemory://observation/obs_muo0hryl_653e372d4ef9
tags: ["session gateway integration", "active project selection", "profile and project context", "reusable data interface for UI state", "loading and error state handling", "hermes_cli ModuleNotFoundError", "task"]
timestamp: 2026-09-30T11:18:17.803367+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

The task is to unify session gateway, profile, and project context behind a reusable UI data interface with safe loading, error, and invalid-project handling. Early worker attempts failed because the Hermes CLI module was missing, so the task was retried after being unblocked and is now in run 17.

## Facts
- Task t_d7ec1037 is titled "Integrate session gateway, profile, and project context" with status running, assignee default, priority 0, and workspace path /Users/davec/Work/spotlights/DXF.
- The task requires inspecting session state, routing, and gateway APIs to find the canonical source for the active gateway, profile, and project, then adding a reusable data interface that exposes these values to UI components and supports changing the active project for the current profile.
- Acceptance criteria are that the UI can read all three context values, selecting a valid project updates canonical session/project state, and invalid or unavailable projects are rejected safely while preserving existing behavior when values are unavailable.
- Runs 11 and 12 crashed with ModuleNotFoundError for hermes_cli and the dispatcher gave up after 2 failures; the task was later unblocked and claimed for run 17, which spawned pid 93208.

## Concepts
- session gateway integration
- active project selection
- profile and project context
- reusable data interface for UI state
- loading and error state handling
- hermes_cli ModuleNotFoundError

## Files
- `/Users/davec/Work/spotlights/DXF`

_Importance: 5 · Confidence: 1_
