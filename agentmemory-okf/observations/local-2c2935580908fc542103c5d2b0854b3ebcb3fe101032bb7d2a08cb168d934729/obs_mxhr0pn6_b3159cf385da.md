---
type: CommandRun
title: Git Merge Conflict Classification
description: Running hermes-verify-classify.py to analyze merge diffs
resource: agentmemory://observation/obs_mxhr0pn6_b3159cf385da
tags: ["git merge conflict resolution", "upstream change dropping", "diff classification", "commandrun"]
timestamp: 2026-12-10T16:05:35.058000+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

The tool executed a classification script to audit a merge between branch 5057eaa3a4 and 97b7187a78. It identifies which upstream changes were intentionally dropped and which files required manual hand-resolution during the merge process.

## Facts
- The script compares 'ours' (HEAD) vs 'theirs' (MERGE_HEAD) across multiple files.
- Multiple files (e.g., apps/desktop/src/i18n/en_projects.ts) are classified as 'OURS (upstream change dropped)'.
- Several files are marked as 'MIXED (hand-resolved)', indicating manual conflict resolution occurred.
- Significant changes detected in tui_gateway/methods_session.py (+10/-7 vs +310/-186).

## Concepts
- git merge conflict resolution
- upstream change dropping
- diff classification

## Files
- `apps/desktop/src/app/chat/sidebar/projects/project-menu.test.tsx`
- `apps/desktop/src/app/chat/sidebar/projects/project-menu.tsx`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.test.tsx`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/i18n/de_projects.ts`
- `apps/desktop/src/i18n/en_projects.ts`
- `apps/desktop/src/i18n/es_projects.ts`
- `apps/desktop/src/i18n/fr_projects.ts`
- `apps/desktop/src/i18n/ja_projects.ts`
- `apps/desktop/src/i18n/overlay-gaps.json`
- `apps/desktop/src/i18n/ru_projects.ts`
- `apps/desktop/src/i18n/types_projects.ts`
- `apps/desktop/src/i18n/zh_projects.ts`
- `apps/desktop/src/store/projects.ts`
- `cli.py`
- `gateway/run_inbound_hooks.py`
- `gateway/session_controls.py`
- `hermes_cli/config_defaults.py`
- `tests/gateway/test_session_profile_move_authority.py`
- `tests/hermes_cli/test_projects_db.py`
- `tests/tui_gateway/test_session_profile_move.py`
- `tui_gateway/methods_session.py`

_Importance: 5 · Confidence: 1_
