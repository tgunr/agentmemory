---
type: file_write
title: Wrote bisect2.sh diagnostic for autojump.zsh parse errors
description: Tests sourcing autojump.zsh under empty, .zshrc, init.zsh, sheldon, and syntax-highlighting setups
resource: agentmemory://observation/obs_muuux3sr_45c5ab29ba2c
tags: ["zsh", "autojump", "bisect debugging", "parse error", "sheldon", "zsh-syntax-highlighting", "file_write"]
timestamp: 2026-10-05T06:16:38.519177+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 4
confidence: 1
---
# Summary

A diagnostic script was written to bisect which zsh configuration causes autojump.zsh to fail to source. It runs isolated zsh instances with progressively more of the user's setup to narrow down parse errors, including a check for zsh-syntax-highlighting interference.

## Facts
- Created /private/tmp/hermes-verify-aj/bisect2.sh (735 bytes)
- Defines try() that runs zsh -f -i -c sourcing a setup file then autojump.zsh, grepping for parse errors
- Tests setups: empty, ~/.zshrc, ~/.startup/zsh/init.zsh, eval sheldon source, and zsh-syntax-highlighting suspend
- Targets /Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh

## Concepts
- zsh
- autojump
- bisect debugging
- parse error
- sheldon
- zsh-syntax-highlighting

## Files
- `/private/tmp/hermes-verify-aj/bisect2.sh`

_Importance: 4 · Confidence: 1_
