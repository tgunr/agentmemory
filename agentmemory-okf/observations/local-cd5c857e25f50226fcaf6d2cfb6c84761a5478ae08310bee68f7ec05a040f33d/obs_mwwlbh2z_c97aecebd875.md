---
type: CommandRun
title: Search for overlay-gaps update logic
description: Grep command in i18n test file
resource: agentmemory://observation/obs_mwwlbh2z_c97aecebd875
tags: ["i18n overlay gaps", "vitest", "environment variable triggers", "overlay-gaps.json", "commandrun"]
timestamp: 2026-11-25T20:42:49.787603+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 4
confidence: 1
---
# Summary

The user searched for keywords related to overlay gaps and file writing in the i18n test suite. This revealed the specific mechanism (environment variable and vitest) used to regenerate the localization gap mapping file.

## Facts
- File `src/i18n/overlay-completeness.test.ts` contains logic to update `overlay-gaps.json`.
- The update is triggered by setting the `OVERLAY_GAPS_UPDATE=1` environment variable.
- The test uses `writeFileSync` to write the updated gaps to `overlay-gaps.json`.

## Concepts
- i18n overlay gaps
- vitest
- environment variable triggers
- overlay-gaps.json

## Files
- `/Users/davec/.hermes/.git/modules/hermes-agent/.worktrees/merge-project/apps/desktop/src/i18n/overlay-completeness.test.ts`
- `/Users/davec/.hermes/.git/modules/hermes-agent/.worktrees/merge-project/apps/desktop/src/i18n/overlay-gaps.json`

_Importance: 4 · Confidence: 1_
