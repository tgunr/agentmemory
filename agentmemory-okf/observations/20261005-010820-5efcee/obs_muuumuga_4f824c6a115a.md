---
type: CommandRun
title: Syntax checks on autojump.zsh
description: zsh validation passes; POSIX sh rejects zsh-specific background syntax
resource: agentmemory://observation/obs_muuumuga_4f824c6a115a
tags: ["zsh syntax", "POSIX sh compatibility", "background job operator &!", "autojump", "commandrun"]
timestamp: 2026-10-05T06:08:39.847777+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 4
confidence: 1
---
# Summary

The script passes zsh syntax validation but fails POSIX sh validation because it uses zsh-specific background-job syntax (&! ). This confirms the file is intended for zsh and is not portable to /bin/sh.

## Facts
- zsh -n autojump.zsh exited 0 in /Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin.
- /bin/sh -n autojump.zsh exited 2 with a syntax error near unexpected token newline at line 38.
- Line 38 contains: autojump --add "$(pwd)" >/dev/null 2>>${AUTOJUMP_ERROR_PATH} &!
- Line 85 begins with "jo() {" and autojump.zsh is ASCII text.

## Concepts
- zsh syntax
- POSIX sh compatibility
- background job operator &!
- autojump

## Files
- `/Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh`

_Importance: 4 · Confidence: 1_
