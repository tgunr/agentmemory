---
type: CommandRun
title: Check git status and stash list
description: Inspecting repository state in hermes-agent
resource: agentmemory://observation/obs_muult5p2_9e863471c8a9
tags: ["git status", "git stash", "workspace state", "commandrun"]
timestamp: 2026-10-05T02:01:37.811549+00:00
source: agentmemory
session_id: cron_579965e2d62f_20261004_210009
importance: 2
confidence: 1
---
# Summary

The agent checked the current working directory state to identify modified and untracked files. This provides context on the current workspace cleanliness and existing stashes before proceeding with tasks.

## Facts
- Current branch is main
- Multiple modified files in apps/desktop, apps/shared, locales, and tui_gateway
- Several untracked files in apps/desktop and tests/tui_gateway
- Five stashes exist, including a recent update autostash from 2026-09-27

## Concepts
- git status
- git stash
- workspace state

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/i18n/en.ts`
- `apps/desktop/src/i18n/types.ts`
- `apps/shared/src/gateway-contract.generated.ts`
- `apps/shared/src/gateway-contract.openrpc.json`
- `locales/_keys.desktop.json`
- `tui_gateway/contracts/prompt_voice.py`
- `tui_gateway/methods_prompt.py`
- `apps/desktop/src/app/shell/session-context-rail.dom.test.tsx`
- `apps/desktop/src/app/shell/session-context-rail.test.ts`
- `apps/desktop/src/app/shell/session-context-rail.tsx`
- `tests/tui_gateway/test_bang_gateway.py`

_Importance: 2 · Confidence: 1_
