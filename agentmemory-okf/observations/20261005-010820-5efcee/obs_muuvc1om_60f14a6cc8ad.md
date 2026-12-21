---
type: CommandRun
title: Git status inspection in hermes-agent repository
description: cd ~/.hermes/hermes-agent; checked modified files, commits, branch, diffstat
resource: agentmemory://observation/obs_muuvc1om_60f14a6cc8ad
tags: ["git status", "git diffstat", "working tree inspection", "commandrun"]
timestamp: 2026-10-05T06:28:15.619535+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 5
confidence: 1
---
# Summary

Ran git inspection commands in the hermes-agent repo to assess working tree state. Found 12 modified files on branch main with recent activity dated 2026-09-30. The diffstat shows 8 files with 153 insertions and 36 deletions, with methods_prompt.py being the most significant change. Recent commits indicate ongoing work on desktop status bar features and TUI gateway functionality.

## Facts
- 12 modified files in git status --porcelain
- Branch: main
- Diffstat: 8 files changed, 153 insertions, 36 deletions
- Largest change: tui_gateway/methods_prompt.py (+62 lines)
- Most files mtime: 2026-09-30 15:55
- Recent commits include session-context store, project switcher status bar, Kilo usage meter
- Modified files span apps/desktop, apps/shared, locales, tui_gateway, tests/tui_gateway

## Concepts
- git status
- git diffstat
- working tree inspection

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.tsx`
- `apps/desktop/src/i18n/en.ts`
- `apps/desktop/src/i18n/types.ts`
- `apps/shared/src/gateway-contract.generated.ts`
- `apps/shared/src/gateway-contract.openrpc.json`
- `locales/_keys.desktop.json`
- `tui_gateway/contracts/prompt_voice.py`
- `tui_gateway/methods_prompt.py`
- `apps/desktop/src/app/shell/session-context-rail.tsx`
- `tests/tui_gateway/test_bang_gateway.py`

_Importance: 5 · Confidence: 1_
