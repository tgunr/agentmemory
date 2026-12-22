---
type: FileRead
title: Viewed project slash command tests
description: Last 25 lines of projectsSlashCommand.test.ts in ui-tui
resource: agentmemory://observation/obs_mvwp0mu2_236f3c1f056e
tags: ["vitest unit testing", "slash command handler", "TUI project management", "fileread"]
timestamp: 2026-10-31T17:46:40.150835+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 2
confidence: 1
---
# Summary

Viewed the tail of the projectsSlashCommand.test.ts file, revealing two unit tests for the /projects slash command: one verifying the command rejects moves during an active turn by reporting 'session busy' without calling session.cwd.set, and another verifying unknown project arguments produce a 'no Project matches' message. Both tests use vitest mocks for request, sys, and a ctxWith helper.

## Facts
- Command: tail -25 src/__tests__/projectsSlashCommand.test.ts in ~/.hermes/hermes-agent/ui-tui
- Test 'refuses to move while a turn is running': asserts 'session busy' message and no 'session.cwd.set' request when busy is true
- Test 'reports an unknown project instead of doing nothing': asserts 'no Project matches' message for arg 'nope'
- Tests use vitest (vi.fn, vi.waitFor) with mocked request, sys, and ctxWith helper

## Concepts
- vitest unit testing
- slash command handler
- TUI project management

## Files
- `~/.hermes/hermes-agent/ui-tui/src/__tests__/projectsSlashCommand.test.ts`

_Importance: 2 · Confidence: 1_
