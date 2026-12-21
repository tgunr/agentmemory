---
type: CommandRun
title: zsh autojump probe reveals parse errors
description: Diagnostic probe of autojump/zsh configuration
resource: agentmemory://observation/obs_muuv5qrq_38ae8a0e827e
tags: ["zsh parse error", "autojump", "zoxide chpwd hook", "shell probe script", "commandrun"]
timestamp: 2026-10-05T06:23:21.538079+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 3
confidence: 1
---
# Summary

A shell probe of the autojump/zsh setup showed repeated parse errors in autojump.zsh and in a user zsh probe file, while the j, jo, and jc definitions persisted and the chpwd hook remained wired to zoxide's autojump_chpwd. This indicates a syntax problem in sourced shell files rather than missing function definitions.

## Facts
- Command executed /tmp/hermes-verify-aj/probe4.sh with /bin/zsh, piped through head -40.
- autojump.zsh line 85 reports a parse error near `()` both before and after re-sourcing.
- Before re-source: j is a function, jo is an alias, jc is a function, jco is none; no j* aliases or functions were listed.
- chpwd hook is bound to __zoxide_hook autojump_chpwd.
- After re-sourcing autojump.zsh, the same parse error and same j/jo/jc/jco states occurred.
- Manually defining jo produced a parse error at /Users/davec/.zprobe4.zsh line 14 near `()`.

## Concepts
- zsh parse error
- autojump
- zoxide chpwd hook
- shell probe script

## Files
- `/tmp/hermes-verify-aj/probe4.sh`
- `/Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh`
- `/Users/davec/.zprobe4.zsh`

_Importance: 3 · Confidence: 1_
