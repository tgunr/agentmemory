---
type: CommandRun
title: Desktop vitest run reports 9 failed test files and 12 failed tests
description: Ran from ~/.hermes/hermes-agent with git stash/pop around test execution
resource: agentmemory://observation/obs_muo8rrgd_c3ca68c91b8d
tags: ["vitest", "test failure", "git stash", "desktop app testing", "commandrun"]
timestamp: 2026-09-30T15:10:00.629672+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 5
confidence: 1
---
# Summary

Ran the desktop app vitest suite while temporarily stashing local changes, then restored them. The run completed with exit code 0 but reported 9 failed test files and 12 individual test failures out of over 13,000 tests. Git status after stash pop shows four modified files and three new untracked session-context-rail files, suggesting recent in-progress work in the desktop shell.

## Facts
- Command: stashed changes (including untracked), ran vitest in apps/desktop, popped stash, showed git status
- Test Files: 9 failed | 1451 passed | 7 skipped (1467 total)
- Tests: 12 failed | 13094 passed | 25 skipped (13131 total)
- Exit code: 0; command completed successfully despite test failures
- Modified files after stash pop: apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx, apps/desktop/src/i18n/en.ts, apps/desktop/src/i18n/types.ts, locales/_keys.desktop.json
- Untracked new files: apps/desktop/src/app/shell/session-context-rail.dom.test.tsx, session-context-rail.test.ts, session-context-rail.tsx
- Working directory: /Users/davec/.hermes/hermes-agent

## Concepts
- vitest
- test failure
- git stash
- desktop app testing

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/i18n/en.ts`
- `apps/desktop/src/i18n/types.ts`
- `locales/_keys.desktop.json`
- `apps/desktop/src/app/shell/session-context-rail.dom.test.tsx`
- `apps/desktop/src/app/shell/session-context-rail.test.ts`
- `apps/desktop/src/app/shell/session-context-rail.tsx`

_Importance: 5 · Confidence: 1_
