---
type: CommandRun
title: UI Test Suite Execution Failure
description: Running npm run test:ui in desktop app directory
resource: agentmemory://observation/obs_ms6poqvt_fa9e6cb1181c
tags: ["vitest", "npm test failure", "UI testing", "bash syntax error", "commandrun"]
timestamp: 2026-07-29T23:24:17.557926+00:00
source: agentmemory
session_id: 20260729_175210_e08bb1
importance: 6
confidence: 1
---
# Summary

The UI test suite was executed using vitest, resulting in significant failures (107 tests). The output also shows shell environment configuration errors (syntax error in precmd_functions) which might affect the execution environment.

## Facts
- Command: npm run test:ui
- Test framework: vitest (project: ui)
- Test results: 17 files failed, 107 tests failed out of 315 files/2800 tests passed
- Exit code: 1
- Detected bash syntax error in eval during shell startup, though tests proceeded to run

## Concepts
- vitest
- npm test failure
- UI testing
- bash syntax error

## Files
- `~/.hermes/hermes-agent/apps/desktop`

_Importance: 6 · Confidence: 1_
