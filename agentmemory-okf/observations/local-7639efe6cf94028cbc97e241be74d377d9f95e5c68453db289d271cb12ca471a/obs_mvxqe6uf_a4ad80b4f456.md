---
type: discovery
title: Verify NO_PROJECT_ID consistency across frontend and backend
description: Checking project ID synchronization between desktop and TUI gateway
resource: agentmemory://observation/obs_mvxqe6uf_a4ad80b4f456
tags: ["project identification", "backend-frontend synchronization", "homeless sessions", "workspace grouping", "discovery"]
timestamp: 2026-11-01T11:12:58.402585+00:00
source: agentmemory
session_id: local-7639efe6cf94028cbc97e241be74d377d9f95e5c68453db289d271cb12ca471a
importance: 5
confidence: 1
---
# Summary

The search confirmed that both the desktop frontend and the TUI gateway backend use the identical string '__no_project__' to represent the 'Home' bucket/no-project state. This ensures consistency in how unowned sessions are categorized and displayed across the stack.

## Facts
- Frontend constant `NO_PROJECT_ID` in `workspace-groups.ts` is set to `'__no_project__'`
- Backend constant `NO_PROJECT_ID` in `project_tree.py` is set to `"__no_project__"`
- The backend uses a `homeless` list to manage sessions without a claimed project

## Concepts
- project identification
- backend-frontend synchronization
- homeless sessions
- workspace grouping

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`
- `~/.hermes/hermes-agent/tui_gateway/project_tree.py`

_Importance: 5 · Confidence: 1_
