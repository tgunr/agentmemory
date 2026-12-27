---
type: discovery
title: Unresolved git merge conflicts in project-menu.tsx
description: Terminal search found conflict markers in the sidebar project menu component
resource: agentmemory://observation/obs_mxm47m2d_f31313dafaac
tags: ["git merge conflict", "project menu archive feature", "useProjectActions hook", "discovery"]
timestamp: 2026-12-13T17:25:56.725160+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 5
confidence: 1
---
# Summary

A terminal command searched for unresolved merge conflict markers in project-menu.tsx and found three conflict blocks. The incoming commit introduces an archive feature for projects from the sidebar, adding archiveItem and confirmDialog to the project actions menu. These conflicts must be resolved before the code can compile or be used.

## Facts
- Command searched apps/desktop/src/app/chat/sidebar/projects/project-menu.tsx for merge conflict markers
- Three conflict blocks found between HEAD and commit 05254116f9
- Commit message: feat(desktop): archive Projects from the sidebar and switch them from the statusbar
- Conflicts add archiveItem and confirmDialog to useProjectActions return value
- Working directory: /Users/davec/.hermes/hermes-agent
- Command exit code was 0; no runtime error

## Concepts
- git merge conflict
- project menu archive feature
- useProjectActions hook

## Files
- `apps/desktop/src/app/chat/sidebar/projects/project-menu.tsx`

_Importance: 5 · Confidence: 1_
