---
type: CommandRun
title: Vitest run of use-prompt-actions test fails: window is not defined
description: All 37 tests in index.test.tsx fail under vitest in the desktop app
resource: agentmemory://observation/obs_mrxfle6n_6434c81193d7
tags: ["vitest test environment", "jsdom window not defined", "Object.defineProperty window mock", "React hook testing", "uploadComposerAttachment", "commandrun"]
timestamp: 2026-07-23T11:31:49.387838+00:00
source: agentmemory
session_id: 20260722_161423_6e28d6
importance: 6
confidence: 1
---
# Summary

The vitest run for the use-prompt-actions hook test file failed entirely because the tests execute in a Node environment where window is undefined, so the Object.defineProperty(window, 'hermesDesktop', ...) setup throws ReferenceError at file scope. The zero setup/environment time indicates the jsdom (or happy-dom) environment is not configured for this file/project in the vitest config. This blocks all 37 tests and points to a test-environment configuration fix rather than a product code bug.

## Facts
- Command: cd /Users/davec/.hermes/hermes-agent/apps/desktop && npx vitest run src/app/session/hooks/use-prompt-actions/index.test.tsx 2>&1 | tail -25
- Result: 1 test file failed, 37 tests failed (37), 0 passed; duration 932ms
- Reported timings: setup 0ms, environment 0ms — no test environment (jsdom/happy-dom) appears to be initialized
- Error: ReferenceError: window is not defined, thrown at Object.defineProperty(window, 'hermesDesktop', ...) near lines 1303 and 1326
- Failing case names include "uploadComposerAttachment remote read failures > passes non-cap read errors through unchanged"
- Tests rely on a mocked window.hermesDesktop object defined with configurable: true
- exit_code reported as 0 due to pipe to tail masking the vitest failure status

## Concepts
- vitest test environment
- jsdom window not defined
- Object.defineProperty window mock
- React hook testing
- uploadComposerAttachment

## Files
- `apps/desktop/src/app/session/hooks/use-prompt-actions/index.test.tsx`

_Importance: 6 · Confidence: 1_
