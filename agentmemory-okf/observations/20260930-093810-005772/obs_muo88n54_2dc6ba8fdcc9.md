---
type: CommandRun
title: Vitest session context rail tests: 4 failures
description: Running DOM tests for SessionContextRail in the desktop app
resource: agentmemory://observation/obs_muo88n54_2dc6ba8fdcc9
tags: ["vitest", "Testing Library", "DOM testing", "accessible roles", "SessionContextRail", "commandrun"]
timestamp: 2026-09-30T14:55:08.580733+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 5
confidence: 1
---
# Summary

The terminal command ran the SessionContextRail DOM test suite and surfaced four failing assertions. The failures involve missing or incorrect UI labels and accessible button names, suggesting the component render or test expectations are out of sync. This matters because the test suite is currently red and needs investigation.

## Facts
- Test file src/app/shell/session-context-rail.dom.test.tsx failed with 4 failed and 3 passed out of 7 tests in 3.87s.
- One assertion expected the session context trigger text to contain 'All projects' but received '…default…'.
- Another test could not find an accessible button named /session context/i; Testing Library reported the rendered body as empty.
- Command was run from /Users/davec/.hermes/hermes-agent/apps/desktop using ../../node_modules/.bin/vitest and filtered with grep/tail; process exit code was 0.

## Concepts
- vitest
- Testing Library
- DOM testing
- accessible roles
- SessionContextRail

## Files
- `src/app/shell/session-context-rail.dom.test.tsx`

_Importance: 5 · Confidence: 1_
