---
type: CommandRun
title: Inspect statusbar-prefs.ts hidden-by-default config in git history
description: git show of apps/desktop/src/store/statusbar-prefs.ts at three commits in hermes-agent
resource: agentmemory://observation/obs_mv2qhwhf_4cb31bb55e87
tags: ["Svelte store", "statusbar preferences", "hidden-by-default UI items", "persistence codec", "git show", "status bar diagnostics", "commandrun"]
timestamp: 2026-10-10T18:35:00.144202+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 6
confidence: 1
---
# Summary

The command inspected statusbar-prefs.ts across three git commits to understand the status bar's hidden-by-default behavior and persistence strategy. Two commits showed identical config; the third failed. This documents which status bar items start hidden and why, plus the storage format decision.

## Facts
- File inspected: apps/desktop/src/store/statusbar-prefs.ts in repo /Users/davec/.hermes/hermes-agent (workdir ~/.hermes/hermes-agent).
- toggleStatusbarVisible() toggles the $statusbarVisible Svelte store via $statusbarVisible.set(!$statusbarVisible.get()).
- STATUSBAR_HIDDEN_BY_DEFAULT (10 items): 'agents', 'cache-hit-rate', 'context-usage', 'cron', 'running-timer', 'session-timer', 'system-resources', 'terminal', 'tokens-per-second', 'webhooks'.
- Rationale in comments: route shortcuts (cron/webhooks/agents) and the terminal toggle are navigation, not status, so hidden; the approval pill (yolo zap) stays visible; per-turn session readouts (running/session timers, context meter, cache hit rate, tokens/sec) are diagnostics hidden by default.
- Preferences are stored as the explicit hidden set (not the visible set) so items added in later versions appear for existing users; empty array is a valid value meaning everything turned on.
- Uses a sanitizing json codec rather than Codecs.stringArray, because stringArray drops the key when empty and would resurrect the defaults on next launch; a sanitizeHiddenIds sanitizer is defined (body truncated).
- Commits f86276d2eb and 42172ab2de15 returned identical content; commit 9bd9cd91f0 failed with rc 128.

## Concepts
- Svelte store
- statusbar preferences
- hidden-by-default UI items
- persistence codec
- git show
- status bar diagnostics

## Files
- `apps/desktop/src/store/statusbar-prefs.ts`

_Importance: 6 · Confidence: 1_
