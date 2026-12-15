---
type: CommandRun
title: Inspect git history and diff
description: Reviewing recent changes in the hermes-agent repository
resource: agentmemory://observation/obs_mwvbnkfm_ff950f75c4a8
tags: ["git log", "project hierarchy", "desktop sidebar", "parent/child relationship", "commandrun"]
timestamp: 2026-11-24T23:24:31.666739+00:00
source: agentmemory
session_id: local-063021bf49da52fd6c73224ce9431483a9de6723fe114f33019f12a2cc50ec94
importance: 4
confidence: 1
---
# Summary

The user executed a git log and diff command to understand the current state of the codebase. This reveals recent work on project hierarchy implementation across the desktop client and backend services.

## Facts
- Recent commits include feat(desktop): render project hierarchy and feat(projects): add parent/child hierarchy to project store.
- Changes affect desktop sidebar, status bar, project types, and backend project management (hermes_cli and tui_gateway).
- Total changes: 7 files, 157 insertions, 29 deletions.

## Concepts
- git log
- project hierarchy
- desktop sidebar
- parent/child relationship

## Files
- `apps/desktop/src/app/chat/sidebar/index.tsx`
- `apps/desktop/src/app/chat/sidebar/projects/workspace-groups.ts`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/types/hermes.ts`
- `hermes_cli/projects_db.py`
- `tui_gateway/methods_projects.py`
- `tui_gateway/project_tree.py`

_Importance: 4 · Confidence: 1_
