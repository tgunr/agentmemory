---
type: CommandRun
title: Inspect statusbar prefs and i18n localSetup references
description: Read statusbar-prefs.ts sections and queried commit f86276d2eb i18n files
resource: agentmemory://observation/obs_mv2qi0mw_f8c80c1e8e8f
tags: ["statusbar preferences", "persisted atom", "JSON codec", "legacy migration", "i18n localSetup", "commandrun"]
timestamp: 2026-10-10T18:35:05.523849+00:00
source: agentmemory
session_id: 20261010_125129_b40f5d
importance: 3
confidence: 1
---
# Summary

The command displayed the statusbar preference implementation, including default hidden items, sanitizing persistence, legacy migration, and reset logic. It also queried a prior commit's English and type i18n files for `localSetup`, but that output is not visible in the captured result.

## Facts
- STATUSBAR_HIDDEN_BY_DEFAULT contains agents, cache-hit-rate, context-usage, cron, running-timer, session-timer, system-resources, terminal, tokens-per-second, webhooks.
- sanitizeHiddenIds keeps only non-empty strings from arrays.
- legacyHiddenSeed reads LEGACY_HIDDEN_STORAGE_KEY (`hermes.desktop.statusbarHidden`); if absent returns defaults, otherwise parses JSON, filters out `approval-mode`, and falls back to defaults on parse failure.
- `$statusbarHiddenIds` uses persistentAtom with `Codecs.json<string[]>(sanitizeHiddenIds)` under `hermes.desktop.statusbarHidden.v2`.
- setStatusbarItemVisible adds or removes an id from the hidden list when the requested visibility differs.
- isStatusbarLayoutDefault compares the hidden set to STATUSBAR_HIDDEN_BY_DEFAULT by size and membership.
- resetStatusbarLayout restores only item hidden ids, not whole-bar visibility.
- Whole-bar visibility uses `hermes.desktop.statusbarVisible.v2` and is on by default; v1 is intentionally not seeded.
- The shown terminal output includes statusbar-prefs.ts content; the i18n grep output is not visible.

## Concepts
- statusbar preferences
- persisted atom
- JSON codec
- legacy migration
- i18n localSetup

## Files
- `apps/desktop/src/store/statusbar-prefs.ts`
- `apps/desktop/src/i18n/en.ts`
- `apps/desktop/src/i18n/types.ts`

_Importance: 3 · Confidence: 1_
