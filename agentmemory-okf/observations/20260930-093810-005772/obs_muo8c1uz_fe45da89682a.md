---
type: CommandRun
title: Vitest SessionContextRail DOM tests have 2 failures
description: Ran the session context rail DOM test and saw multiple-element query errors.
resource: agentmemory://observation/obs_muo8c1uz_fe45da89682a
tags: ["Vitest", "DOM testing", "Testing Library element queries", "multiple elements matched", "SessionContextRail", "dropdown menu labels", "commandrun"]
timestamp: 2026-09-30T14:57:47.625339+00:00
source: agentmemory
session_id: 20260930_093810_005772
importance: 4
confidence: 1
---
# Summary

The session context rail DOM test suite is failing because its query for a single element is ambiguous: multiple visible dropdown/status elements match the text pattern. This matters because the test expects one popup labeling Gateway, Profile and Project, and the second failure concerns a missing backend projects surface.

## Facts
- Ran vitest v4.1.10 from /Users/davec/.hermes/hermes-agent/apps/desktop for src/app/shell/session-context-rail.dom.test.tsx.
- The test file reported 7 tests with 2 failures in 146ms.
- Failing tests were “opens one popup that labels Gateway, Profile and Project” and “says so when the backend has no projects surface, rather than hiding Project”.
- First failure was TestingLibraryElementError: Found multiple elements with the text regex /./; visible matches included a dropdown-menu-label “Session context”, a dropdown-menu-label containing a codicon-server icon and “Gateway”, and a role=status element with “No gateways registered yet.”
- The command reported exit_code 0 even though 2 tests failed.

## Concepts
- Vitest
- DOM testing
- Testing Library element queries
- multiple elements matched
- SessionContextRail
- dropdown menu labels

## Files
- `src/app/shell/session-context-rail.dom.test.tsx`

_Importance: 4 · Confidence: 1_
