---
type: CommandRun
title: Bisect narrows zsh config issue to autojump parse error
description: Running bisect2.sh to isolate zsh startup problem
resource: agentmemory://observation/obs_muuuxaoq_14c5fb52b319
tags: ["zsh bisect debugging", "autojump.zsh parse error", "zsh-syntax-highlighting", "commandrun"]
timestamp: 2026-10-05T06:16:47.448128+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 5
confidence: 1
---
# Summary

Ran a bisect script to narrow down a zsh configuration issue. The output shows a persistent parse error near `()` in autojump.zsh line 85 across multiple test cases, and the investigation is now testing whether zsh-syntax-highlighting is a factor, with the suspend-highlight case also returning 0.

## Facts
- Command: /bin/zsh /tmp/hermes-verify-aj/bisect2.sh 2&>1 | tail -20
- Parse error near `()` in autojump.zsh line 85
- Tests 0-empty, 1-zshrc, 2-init, 3-sourceline all return exit code 0
- Narrowing question: does zsh-syntax-highlighting matter? suspend-highlight test returns 0
- Exit code: 0

## Concepts
- zsh bisect debugging
- autojump.zsh parse error
- zsh-syntax-highlighting

## Files
- `/tmp/hermes-verify-aj/bisect2.sh`
- `/Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh`

_Importance: 5 · Confidence: 1_
