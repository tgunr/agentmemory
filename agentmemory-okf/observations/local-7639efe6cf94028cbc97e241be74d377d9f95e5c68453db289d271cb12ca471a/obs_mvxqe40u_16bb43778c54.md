---
type: Search
title: Search for 'isNoProject' pattern across desktop and backend
description: Identifying usage of project absence flag in frontend and backend
resource: agentmemory://observation/obs_mvxqe40u_16bb43778c54
tags: ["isNoProject flag", "React sidebar implementation", "project filtering logic", "TypeScript interfaces", "search"]
timestamp: 2026-11-01T11:12:54.746029+00:00
source: agentmemory
session_id: local-7639efe6cf94028cbc97e241be74d377d9f95e5c68453db289d271cb12ca471a
importance: 4
confidence: 1
---
# Summary

The user searched for references to 'isNoProject' to understand how the system distinguishes between a real project and a 'no project' state. The frontend relies on this flag for UI rendering and filtering, while the backend search did not return immediate matches in the specified files.

## Facts
- The property 'isNoProject' is heavily used in the desktop frontend (React/TypeScript) to handle non-project states.
- Frontend files affected include index.tsx, project-filter.ts, and projects/model.ts.
- The search for backend equivalents ('is_no_project' or 'No project') in tui_gateway/project_tree.py and hermes_cli/projects_db.py yielded no matches in the provided grep snippet.

## Concepts
- isNoProject flag
- React sidebar implementation
- project filtering logic
- TypeScript interfaces

## Files
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/index.tsx`
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/project-filter.ts`
- `~/.hermes/hermes-agent/apps/desktop/src/app/chat/sidebar/projects/model.ts`
- `~/.hermes/hermes-agent/tui_gateway/project_tree.py`
- `~/.hermes/hermes-agent/hermes_cli/projects_db.py`

_Importance: 4 · Confidence: 1_
