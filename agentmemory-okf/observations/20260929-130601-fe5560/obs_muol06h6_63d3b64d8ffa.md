---
type: CommandRun
title: Confirmed pre-existing test failures via git stash
description: Ran failing test file with changes stashed to isolate pre-existing issues
resource: agentmemory://observation/obs_muol06h6_63d3b64d8ffa
tags: ["git stash", "pre-existing test failures", "TUI gateway tests", "commandrun"]
timestamp: 2026-09-30T20:52:28.744441+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 5
confidence: 1
---
# Summary

Executed a Python script that stashed current git changes, ran the failing TUI gateway server tests on the clean state, then popped the stash. The test run showed 31 failures even without the current changes, confirming these are pre-existing failures unrelated to the working tree modifications. This isolates whether the observed test failures stem from the current feature work or pre-exist on main.

## Facts
- Repo path: /Users/davec/.hermes/hermes-agent
- Test file: tests/tui_gateway/test_tui_gateway_server.py
- With changes stashed: 31 failed, 631 passed in 61.07s
- Failures are pre-existing, not caused by current working changes
- Git stash pop restored working directory successfully
- Branch main diverged from tg/main (21861 vs 1 different commits)
- Modified files after stash pop include use-statusbar-items.tsx, i18n/en.ts, i18n/types.ts, gateway-contract.generated.ts

## Concepts
- git stash
- pre-existing test failures
- TUI gateway tests

## Files
- `/Users/davec/.hermes/hermes-agent`
- `tests/tui_gateway/test_tui_gateway_server.py`
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/i18n/en.ts`
- `apps/desktop/src/i18n/types.ts`
- `apps/shared/src/gateway-contract.generated.ts`

_Importance: 5 · Confidence: 1_
