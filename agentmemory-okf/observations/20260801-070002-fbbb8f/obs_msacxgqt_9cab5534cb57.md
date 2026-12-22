---
type: Observation
title: Hermes sidebar project scoping skill created
description: skill_manage create action for autonomous-ai-agents category
resource: agentmemory://observation/obs_msacxgqt_9cab5534cb57
tags: ["Hermes desktop sidebar project scoping", "cwd synchronization", "active project state management", "observation"]
timestamp: 2026-08-01T12:38:13.962384+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 5
confidence: 1
---
# Summary

A skill documenting a Hermes desktop sidebar bug was created via skill_manage. The bug causes the wrong project to activate when clicking CNC or adding a session, due to followActiveSessionCwd comparing against $projectScope rather than $activeProjectId. The fix switches the comparison to the backend-synced active project store.

## Facts
- Skill name: hermes-sidebar-project-scoping, version 1.0.0, category autonomous-ai-agents
- Bug: Clicking CNC in sidebar switches cwd to Running Horses sub-project instead of staying on CNC
- Root cause: followActiveSessionCwd compares resolved projectId against transient $projectScope instead of persistent $activeProjectId
- Fix: Change comparison to $activeProjectId.get() in apps/desktop/src/store/projects.ts line ~357
- Skill written to /Users/davec/.hermes/profiles/cc/skills/autonomous-ai-agents/hermes-sidebar-project-scoping/SKILL.md

## Concepts
- Hermes desktop sidebar project scoping
- cwd synchronization
- active project state management

## Files
- `apps/desktop/src/store/projects.ts`
- `apps/desktop/src/app/session/hooks/use-message-stream/gateway-event.ts`
- `apps/desktop/src/app/contrib/wiring.tsx`
- `apps/desktop/src/app/chat/sidebar/index.tsx`
- `tui_gateway/project_tree.py`
- `tui_gateway/server.py`
- `/Users/davec/.hermes/profiles/cc/skills/autonomous-ai-agents/hermes-sidebar-project-scoping/SKILL.md`

_Importance: 5 · Confidence: 1_
