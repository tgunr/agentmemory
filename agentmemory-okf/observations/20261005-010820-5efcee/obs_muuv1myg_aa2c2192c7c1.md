---
type: CommandRun
title: zsh bisect identifies init.zsh failing prefix at line 24
description: bisect6.sh executed to locate initialization failure
resource: agentmemory://observation/obs_muuv1myg_aa2c2192c7c1
tags: ["zsh bisect", "shell initialization", "init.zsh", "commandrun"]
timestamp: 2026-10-05T06:20:09.974564+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 5
confidence: 1
---
# Summary

A zsh bisect verification script was run to pinpoint where init.zsh first fails. The script identified line 24 of 28 as the first failing prefix, within a block that sources OS-specific zsh configurations for Linux and Darwin, loads local overrides, and decrements SHLVL. A print builtin error with bad option - was also emitted from line 17 of bisect6.sh.

## Facts
- Command: /bin/zsh /tmp/hermes-verify-aj/bisect6.sh 2&>1 | tail -30
- Exit code: 0, no error reported
- init.zsh first failing prefix: line 24 of 28
- zsh error: print:17: bad option: - in bisect6.sh
- Case statement sources OS-specific configs for Linux and Darwin based on uname -s
- Sources $HOME/.zshrc.local if it exists, then runs ((SHLVL--))

## Concepts
- zsh bisect
- shell initialization
- init.zsh

## Files
- `/tmp/hermes-verify-aj/bisect6.sh`

_Importance: 5 · Confidence: 1_
