---
type: task
title: Build project popup and switching flow
description: Kanban task t_39a7202a for profile-aware project popup and active-session switching
resource: agentmemory://observation/obs_muo0i58j_f7b0fbb9db98
tags: ["project popup", "session/project integration", "active profile projects", "active session project switching", "bottom-rail project context refresh", "loading empty unavailable failure states", "duplicate submission prevention", "accessible popup dismissal", "task"]
timestamp: 2026-09-30T11:18:35.008780+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 5
confidence: 1
---
# Summary

The agent queried kanban task t_39a7202a, which defines implementation of a profile-aware project popup and switching flow in the DXF workspace. The task is gated by a running parent and has child tasks, so the work depends on prior session/project integration and downstream follow-up.

## Facts
- Task t_39a7202a is titled "Build the project popup and switching flow", status todo, assignee default, priority 0, workspace_kind dir at /Users/davec/Work/spotlights/DXF.
- It must use the session/project integration from task 0 to open a popup listing projects available to the active profile, allow selecting a different project, immediately update the active session project, and refresh the bottom-rail project context and other project-dependent views.
- Required states include loading, empty, unavailable, and failure; duplicate submissions must be prevented; after a successful switch the popup must close accessibly and ideally keep the user on the current page.
- Acceptance criteria: popup populated from profile-specific projects, valid selection changes the active project, UI reflects the change, and errors are recoverable.
- Parent t_d7ec1037 is running and unsatisfied; children are t_107d4634 and t_b3d23c77; the task was created by auto-decomposer with no runs or comments yet.

## Concepts
- project popup
- session/project integration
- active profile projects
- active session project switching
- bottom-rail project context refresh
- loading empty unavailable failure states
- duplicate submission prevention
- accessible popup dismissal

## Files
- `/Users/davec/Work/spotlights/DXF`

_Importance: 5 · Confidence: 1_
