---
type: CommandRun
title: Inspected git commit 799482227f for project archiving feature
description: Terminal command showing commit stat and project-menu.tsx diff
resource: agentmemory://observation/obs_mxixaqny_996236e45f29
tags: ["git commit inspection", "project archiving", "sidebar/statusbar UI", "reversible delete", "i18n", "commandrun"]
timestamp: 2026-12-11T11:49:06.814268+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

The agent ran a git show command to inspect commit 799482227f, which implements archiving Projects from the desktop sidebar and moving project switching to the statusbar. The change spans 23 files and makes archiving a reversible alternative to delete, with special handling to clear the active project pointer when the active project is archived. This matters because it changes core project lifecycle behavior across the sidebar, statusbar, store, database layer, and i18n.

## Facts
- Commit hash: 799482227f8fd4ffe98fcf994251393929757fe4
- Commit message: feat(desktop): archive Projects from the sidebar and switch them from the statusbar
- 23 files changed, 332 insertions, 6 deletions
- Key files: project-menu.tsx, project-menu.test.tsx, use-statusbar-items.tsx, use-statusbar-items.test.tsx, store/projects.ts, hermes_cli/projects_db.py, i18n files (de, en, es, fr, ja, ru, zh plus _projects variants), overlay-gaps.json, types.ts, types_projects.ts, tests/tui_gateway/test_projects_rpc.py
- Archiving is delete's reversible sibling; archived folders, chats, and kanban bindings survive and can be restored via Undo
- Archiving the ACTIVE project clears the active pointer in the same transaction (hermes_cli/projects_db.py) to avoid a dangling pointer
- Restore is not symmetric; the project returns inactive and re-activation stays explicit
- Statusbar gains the sidebar tree's door: label shows the project currently in view, menu enters any project or returns to All projects
- Command completed in 303ms with status ok and no error

## Concepts
- git commit inspection
- project archiving
- sidebar/statusbar UI
- reversible delete
- i18n

## Files
- `apps/desktop/src/app/chat/sidebar/projects/project-menu.tsx`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/store/projects.ts`
- `hermes_cli/projects_db.py`

_Importance: 5 · Confidence: 1_
