---
type: file_write
title: Wrote autojump bisect diagnostic script
description: /tmp/hermes-verify-aj/bisect.sh — tests autojump.zsh sourcing under various zsh modes
resource: agentmemory://observation/obs_muuuvhou_f39ef4d67584
tags: ["autojump", "zsh sourcing", "shell debugging", "parse check", "file_write"]
timestamp: 2026-10-05T06:15:23.211213+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 4
confidence: 1
---
# Summary

A diagnostic bash script was created to bisect why autojump's zsh integration may fail to load. It systematically tests sourcing autojump.zsh under interactive, login, and rc-loaded conditions, checks parse validity, and verifies file integrity between disk and zsh's read.

## Facts
- Script path: /tmp/hermes-verify-aj/bisect.sh (928 bytes)
- Targets autojump file: /Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh
- Test A: /bin/zsh -f -i -c sources the file directly and prints A_OK
- Test B: interactive non-login shell with full rc, greps for parse errors / B_SHELLUP / j variable
- Test C: login interactive shell checks interactivecomments option, runs zsh -n parse check, sources file, reports whence -w j
- Test D: compares md5 of on-disk file vs content read by zsh into /tmp/hermes-verify-aj/as-read.txt

## Concepts
- autojump
- zsh sourcing
- shell debugging
- parse check

## Files
- `/tmp/hermes-verify-aj/bisect.sh`
- `/Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh`

_Importance: 4 · Confidence: 1_
