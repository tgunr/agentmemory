---
type: CommandRun
title: Inspected recent git history for desktop shell and statusbar prefs
description: Ran git log in ~/.hermes/hermes-agent to review recent commits touching apps/desktop/src/app/shell/ and statusbar-prefs.ts, plus author davec's personal commits
resource: agentmemory://observation/obs_mv2p1gfp_6fe9e01ddfa1
tags: ["git history", "commit log inspection", "desktop shell", "statusbar preferences", "commandrun"]
timestamp: 2026-10-10T17:54:13.233058+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 3
confidence: 1
---
# Summary

Ran a git log command to review recent changes touching the desktop shell components and statusbar preferences store, then checked for personal commits by author davec. The path-scoped log returned 15 commits related to desktop onboarding, model picker, free-tier statusbar behavior, and composer strip removal. The personal commits filter returned nothing visible.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent
- Command: git log --oneline -15 -- apps/desktop/src/app/shell/ apps/desktop/src/store/statusbar-prefs.ts; echo "=== personal commits"; git log --oneline -30 --author=davec 2>/dev/null | head -30
- Most recent commit: 24051d9084bb feat(desktop): drop the "This could run on your computer" strip above the composer
- 15 commits listed for the desktop shell/statusbar paths, covering onboarding, model picker fixes, free-tier statusbar race, Terms and Privacy butterbar, and component split for onboarding ratchets
- The "=== personal commits" section produced no visible output (no commits by davec shown)
- Exit code 0, no error

## Concepts
- git history
- commit log inspection
- desktop shell
- statusbar preferences

## Files
- `apps/desktop/src/app/shell/`
- `apps/desktop/src/store/statusbar-prefs.ts`

_Importance: 3 · Confidence: 1_
