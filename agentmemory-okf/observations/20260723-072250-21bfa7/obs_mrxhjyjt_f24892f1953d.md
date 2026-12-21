---
type: CommandRun
title: Failed remote patch to root zsh PATH for Linuxbrew
description: Attempted to edit /root/.startup/zsh/root/init.zsh on pve.root via SSH
resource: agentmemory://observation/obs_mrxhjyjt_f24892f1953d
tags: ["Linuxbrew", "PATH configuration", "HOMEBREW environment variables", "zsh init.zsh", "remote SSH patching", "shell quoting and heredoc syntax errors", "commandrun"]
timestamp: 2026-07-23T12:26:41.700608+00:00
source: agentmemory
session_id: 20260723_072250_21bfa7
importance: 5
confidence: 1
---
# Summary

An SSH-based remote patch tried to add shared Linuxbrew environment configuration to root's zsh init file. The embedded script failed before writing due to a syntax/quoting problem, so the file was not modified and no backup was created. The misleading exit 0 means the failure should be treated as unsuccessful.

## Facts
- Used hermes_tools.terminal to run an SSH command against pve.root with a 30-second timeout.
- Intended patch replaced the root PATH line in /root/.startup/zsh/root/init.zsh with Linuxbrew bin and sbin paths plus HOMEBREW_PREFIX, HOMEBREW_CELLAR, HOMEBREW_REPOSITORY, and HOMEBREW_NO_AUTO_UPDATE=1.
- Intended backup path was /root/.startup/zsh/root/init.zsh.brew-path followed by a YYYYMMDD-HHMMSS timestamp.
- Remote Python execution failed with SyntaxError because the old assignment was parsed as old = # Root PATH... instead of a triple-quoted string.
- Bash also reported export errors for - and minimal, indicating broken shell parsing of the injected text.
- The wrapper reported status success and printed exit 0 even though the patch and backup write were not successfully completed.

## Concepts
- Linuxbrew
- PATH configuration
- HOMEBREW environment variables
- zsh init.zsh
- remote SSH patching
- shell quoting and heredoc syntax errors

## Files
- `/root/.startup/zsh/root/init.zsh`

_Importance: 5 · Confidence: 1_
