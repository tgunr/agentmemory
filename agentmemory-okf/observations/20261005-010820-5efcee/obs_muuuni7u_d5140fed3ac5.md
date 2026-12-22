---
type: CommandRun
title: Tested autojump.zsh sourcing across multiple shells
description: Diagnostic shell compatibility check for autojump.zsh
resource: agentmemory://observation/obs_muuuni7u_d5140fed3ac5
tags: ["shell compatibility testing", "autojump.zsh", "dotfiles shell configuration", "POSIX sh vs bash vs zsh", "commandrun"]
timestamp: 2026-10-05T06:09:10.648217+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 5
confidence: 1
---
# Summary

Ran a loop to source autojump.zsh in five different shells to diagnose portability issues. sh, dash, ksh, and bash all produced errors related to `local` outside functions, syntax issues, and unsupported options, while zsh loaded it cleanly. The file contains backtick usage at lines 67 and 111. The login shell is zsh, suggesting the primary target shell works but the script is not POSIX/sh compatible.

## Facts
- Command sourced /Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh in /bin/sh, /bin/dash, /bin/ksh, /opt/homebrew/bin/bash, /opt/homebrew/bin/zsh
- /bin/sh failed: line 14 "local: can only be used in a function", line 38 syntax error near unexpected token newline
- /bin/dash failed: syntax error "(" unexpected expecting "fi"
- /bin/ksh failed: line 14 "local: not found"
- /opt/homebrew/bin/bash failed: line 14 "local: can only be used in a function", line 44 "typeset: -U: invalid option"
- /opt/homebrew/bin/zsh sourced cleanly with no errors
- Backticks found in autojump.zsh at lines 67 and 111 referencing `autojump --help`
- Login shell is /usr/bin/zsh; command exit code was 0
- Command was flagged by security scan (HIGH: nested executable body could not be resolved) and auto-approved by smart approval

## Concepts
- shell compatibility testing
- autojump.zsh
- dotfiles shell configuration
- POSIX sh vs bash vs zsh

## Files
- `/Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh`

_Importance: 5 · Confidence: 1_
