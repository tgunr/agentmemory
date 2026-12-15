---
type: CommandRun
title: Vitest integration tests failed
description: Running chat sidebar and shell integration tests via pnpm
resource: agentmemory://observation/obs_mwwjq7r4_2bef83e0ecf7
tags: ["vitest", "integration testing", "react hooks", "array ordering assertion", "commandrun"]
timestamp: 2026-11-25T19:58:18.304781+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 5
confidence: 1
---
# Summary

Ran integration tests for the chat sidebar and shell components. A regression or ordering issue was detected in the use-statusbar-items hook where project names are returned in an unexpected order.

## Facts
- Test file: src/app/shell/hooks/use-statusbar-items.test.tsx
- Failure: projects picker > names the durable active project once the tree arrives
- AssertionError: expected [ 'Factor', 'Home', 'WebSite' ] to deeply equal [ 'Home', 'WebSite', 'Factor' ]
- Test statistics: 1 failed, 337 passed

## Concepts
- vitest
- integration testing
- react hooks
- array ordering assertion

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.test.tsx`

_Importance: 5 · Confidence: 1_
