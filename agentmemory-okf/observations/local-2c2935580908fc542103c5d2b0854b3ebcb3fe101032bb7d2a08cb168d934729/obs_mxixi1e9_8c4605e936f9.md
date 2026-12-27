---
type: Error
title: Unresolved merge conflicts in locales/_keys.desktop.json break i18n:keys
description: pnpm run i18n:keys fails; JSON file has conflict markers at lines 5095 and 5126
resource: agentmemory://observation/obs_mxixi1e9_8c4605e936f9
tags: ["merge conflict", "i18n keys generation", "desktop localization", "error"]
timestamp: 2026-12-11T11:54:47.313914+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 6
confidence: 1
---
# Summary

The i18n keys generation command failed because locales/_keys.desktop.json still contains unresolved Git merge conflict markers. The conflicts involve HEAD versus commit 8e39a235c7. The JSON file is unparseable until these conflicts are resolved.

## Facts
- locales/_keys.desktop.json contains unresolved merge conflict markers at lines 5095 and 5126
- Conflict markers reference HEAD and commit 8e39a235c7 (chore: land stashed lint and desktop i18n index fixes)
- json.load fails at line 5095 column 1 with JSONDecodeError "Expecting value"
- pnpm run i18n:keys exits with code 1
- apps/desktop/src/i18n/en.ts contains 3 occurrences of "promptCacheCold" or "toggleProjects"

## Concepts
- merge conflict
- i18n keys generation
- desktop localization

## Files
- `locales/_keys.desktop.json`
- `apps/desktop/src/i18n/en.ts`

_Importance: 6 · Confidence: 1_
