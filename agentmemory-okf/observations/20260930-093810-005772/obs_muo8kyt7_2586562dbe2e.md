---
type: CommandRun
title: Vitest run reports 13 failing tests in desktop app
description: Ran in ~/.hermes/hermes-agent/apps/desktop, filtered for FAIL lines
resource: agentmemory://observation/obs_muo8kyt7_2586562dbe2e
tags: ["vitest", "Electron desktop app testing", "test failure regression", "commandrun"]
timestamp: 2026-09-30T15:04:43.574799+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 5
confidence: 1
---
# Summary

Executed vitest in the desktop Hermes agent app and filtered results for failures. Thirteen tests failed across ten files, mostly in Electron-related scripts and tests covering native deps, macOS signing, sysroot, uninstall cleanup, remote lifecycle, source backend, and updater checkout source, plus one React component test for the desktop install overlay. This indicates a batch of regressions in desktop/Electron tooling that may warrant investigation.

## Facts
- 13 tests failed, 13108 passed, 25 skipped across 1469 total tests
- 10 test files failed out of 1469 test files
- Failing files include electron scripts (commit-stamp-identity, mac-sign, macos-sysroot-native, prepared-native-deps, stage-native-deps) and electron tests (desktop-uninstall, remote-lifecycle, source-backend, updater/checkout-source)
- One UI test failed: src/components/desktop-install-overlay.test.tsx (first-run setup dismisses failed install on Escape)
- Command exit code was 0 because output was piped through grep

## Concepts
- vitest
- Electron desktop app testing
- test failure regression

## Files
- `~/.hermes/hermes-agent/apps/desktop`

_Importance: 5 · Confidence: 1_
