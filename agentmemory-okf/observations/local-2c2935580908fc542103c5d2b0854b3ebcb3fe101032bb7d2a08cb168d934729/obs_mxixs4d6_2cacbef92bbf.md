---
type: CommandRun
title: Vitest UI test run fails with Vite transform errors
description: process_manage wait for desktop app tests
resource: agentmemory://observation/obs_mxixs4d6_2cacbef92bbf
tags: ["vitest", "Vite transform plugin", "pixelarticons/react", "direnv", "commandrun"]
timestamp: 2026-12-11T12:02:37.722567+00:00
source: agentmemory
session_id: local-2c2935580908fc542103c5d2b0854b3ebcb3fe101032bb7d2a08cb168d934729
importance: 5
confidence: 1
---
# Summary

A vitest run for UI tests in the desktop app failed because Vite could not transform imports from pixelarticons/react. Nine test files failed with zero tests executed. A direnv blocked .envrc warning also appeared, though the process exited with code 0.

## Facts
- Tool process_manage waited on session proc_d303c1203c4d with 180s timeout
- Command ran in ~/.hermes/hermes-agent/apps/desktop: pnpm exec vitest run --project ui on sidebar projects, use-statusbar-items.test.tsx, and session-actions-menu.test.tsx
- Result: 9 test files failed, 0 tests executed, total duration 11.19s
- Vite transform error importing pixelarticons/react/Algorithm.js and pixelarticons/react/AppWindows.js
- direnv warning: /Users/davec/.hermes/hermes-agent/.envrc is blocked, run direnv allow
- Process exit code was 0 despite test failures

## Concepts
- vitest
- Vite transform plugin
- pixelarticons/react
- direnv

## Files
- `~/.hermes/hermes-agent/apps/desktop`
- `src/app/chat/sidebar/projects/`
- `src/app/shell/hooks/use-statusbar-items.test.tsx`
- `src/app/chat/sidebar/session-actions-menu.test.tsx`

_Importance: 5 · Confidence: 1_
