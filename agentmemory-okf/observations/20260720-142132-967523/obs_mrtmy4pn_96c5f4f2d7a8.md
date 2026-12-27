---
type: file_edit
title: Patched hermes-service-debugging skill with regression verification procedure
description: skill_manage action=patch added test-failure baseline instructions to SKILL.md
resource: agentmemory://observation/obs_mrtmy4pn_96c5f4f2d7a8
tags: ["skill management", "test failure regression debugging", "git stash", "vitest", "tsdown bundling", "hermes-service-debugging", "file_edit"]
timestamp: 2026-07-20T19:46:36.247136+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 5
confidence: 1
---
# Summary

The hermes-service-debugging skill documentation was patched to add a verification procedure for distinguishing pre-existing test failures from regressions using git stash and vitest comparisons. It also clarifies that tsc type errors are not a regression gate because tsdown handles bundling without full type-checking.

## Facts
- Patched SKILL.md in skill 'hermes-service-debugging' (1 replacement)
- Added git stash + vitest procedure to prove test failures are pre-existing, not regressions
- Added note: tsc --noEmit emits ~25 errors unrelated to triggers/api.ts or viewer/index.html
- Project ships via tsdown (bundles without full type-check); red tsc is not a regression gate
- Session baseline: 14 failed / 1423 passed identically with and without api.ts/viewer edits

## Concepts
- skill management
- test failure regression debugging
- git stash
- vitest
- tsdown bundling
- hermes-service-debugging

## Files
- `skills/hermes-service-debugging/SKILL.md`

_Importance: 5 · Confidence: 1_
