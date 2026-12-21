---
type: Error
title: Running vitest test with node --test fails
description: Test file scripts/i18n-keys.test.mjs crashes under node --test runner
resource: agentmemory://observation/obs_mwhvmlpf_54d96a215910
tags: ["vitest runner error", "i18n keys test", "node --test", "test runner mismatch", "error"]
timestamp: 2026-11-15T13:34:52.498479+00:00
source: agentmemory
session_id: local-636bc6af6dc730e6c8b010af53006adcbdb7354f33c3f775d2d8a59158ddfbe0
importance: 4
confidence: 1
---
# Summary

Attempted to run the i18n keys test with `node --test`, but the test imports vitest directly and crashes because it requires the vitest runner context. The test file must be executed with vitest's CLI (or converted to node:test) for the i18n key validation to actually run.

## Facts
- Error: "Vitest failed to find the current suite" — vitest is imported directly without running the vitest command
- Scripts/i18n-keys.test.mjs line 10 triggers the vitest assertion error
- Vitest error originates in node_modules/@vitest/runner/dist/chunk-artifact.js
- 1 test failed, 0 passed; exitCode reported as 1 for the subtest, overall command exit_code 0
- Node.js v22.22.3 in apps/desktop
- Fix hint from error: vitest must be run via its own CLI, not node --test

## Concepts
- vitest runner error
- i18n keys test
- node --test
- test runner mismatch

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/scripts/i18n-keys.test.mjs`

_Importance: 4 · Confidence: 1_
