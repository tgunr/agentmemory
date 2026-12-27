---
type: CommandRun
title: Git archaeology: merge conflicts in project-menu.test.tsx since v1.0.3
description: Scanned commits v1.0.3..main for conflict markers in apps/desktop/src/app/chat/sidebar/projects/project-menu.test.tsx
resource: agentmemory://observation/obs_mxm43fnq_8eae74688fd8
tags: ["git archaeology", "merge conflict detection", "desktop projects sidebar", "commandrun"]
timestamp: 2026-12-13T17:22:41.798732+00:00
source: agentmemory
session_id: local-af2d60a8feee2b8ff95c7d61a4629934bbbd696b590f356fc35642c6ecf42411
importance: 4
confidence: 1
---
# Summary

Ran a git rev-list scan over v1.0.3..main checking each commit's version of project-menu.test.tsx for unresolved merge-conflict markers. Five commits (including the desktop archive-Projects feature) contained 2 conflict markers each, while the rest were clean. This identifies which historical commits introduced or retained conflict artifacts in the test file.

## Facts
- 4 commits show 2 conflict markers: 2b1fbf2 (chore: land stashed lint and desktop i18n index fixes), 7ed2412 (chore(config): register auxiliary.compression.context_length), 284a885 (fix(model): honour model.ollama_num_ctx only on a local route), dbdac7e (chore(i18n): register sidebar.clearFilters in the desktop key index)
- 1 commit shows 2 conflict markers: a5ac232 (feat(desktop): archive Projects from the sidebar and switch them from the statusbar)
- Remaining commits (bd5e55b, c880d30, edd143e, 9a2d56b, f897b59, cc76c2e, 427c4f1, 05278c5, a95aea6) show 0 conflict markers
- File scanned: apps/desktop/src/app/chat/sidebar/projects/project-menu.test.tsx

## Concepts
- git archaeology
- merge conflict detection
- desktop projects sidebar

## Files
- `apps/desktop/src/app/chat/sidebar/projects/project-menu.test.tsx`

_Importance: 4 · Confidence: 1_
