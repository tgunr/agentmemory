---
type: CommandRun
title: Prettier formatting check via terminal
description: Checking diffs and formatting compliance in desktop app
resource: agentmemory://observation/obs_mwwjsryy_41d0409c2908
tags: ["Prettier formatting", "code linting", "diff analysis", "pnpm", "commandrun"]
timestamp: 2026-11-25T20:00:17.818941+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 3
confidence: 1
---
# Summary

The user ran a complex shell command to compare current file contents against Prettier-formatted versions using diff. This was done to identify unformatted code in the desktop application, specifically within hooks and sidebar components.

## Facts
- Prettier diff identified a mismatch in use-statusbar-items.test.tsx where a multi-line function was collapsed into a single line.
- The command checked formatting for apps/desktop/src/app/chat/sidebar/index.tsx via git HEAD~2 comparison.
- The command returned head-index-prettier-exit=1, indicating a formatting mismatch.

## Concepts
- Prettier formatting
- code linting
- diff analysis
- pnpm

## Files
- `apps/desktop/src/app/shell/hooks/use-statusbar-items.test.tsx`
- `apps/desktop/src/app/chat/sidebar/index.tsx`

_Importance: 3 · Confidence: 1_
