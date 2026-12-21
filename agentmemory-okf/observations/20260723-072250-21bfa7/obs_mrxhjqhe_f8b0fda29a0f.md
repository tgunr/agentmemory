---
type: Error
title: Patch failed: unable to read /root/.startup/zsh/root/init.zsh
description: Attempted replace-mode patch to add Linuxbrew PATH and Homebrew env for root
resource: agentmemory://observation/obs_mrxhjqhe_f8b0fda29a0f
tags: ["Linuxbrew", "Homebrew environment variables", "PATH configuration", "zsh startup files", "root shell init", "error"]
timestamp: 2026-07-23T12:26:31.243493+00:00
source: agentmemory
session_id: 20260723_072250_21bfa7
importance: 4
confidence: 1
---
# Summary

The patch to add Linuxbrew tool paths and Homebrew environment variables to root's zsh init file failed because the file could not be read at /root/.startup/zsh/root/init.zsh. The change was intended so root shares Linuxbrew Cellar/kegs with the davec user. The path likely does not exist yet or differs, so it must be located or created before re-applying the patch.

## Facts
- Tool: patch, mode: replace
- Target path: /root/.startup/zsh/root/init.zsh
- Error: "Failed to read file: /root/.startup/zsh/root/init.zsh"
- Intended old_string: "# Root PATH - minimal, secure path for root\nexport PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/root/bin"
- Intended new_string prepends /home/linuxbrew/.linuxbrew/bin and /home/linuxbrew/.linuxbrew/sbin to root PATH
- Intended new_string also exports HOMEBREW_PREFIX=/home/linuxbrew/.linuxbrew, HOMEBREW_CELLAR=/home/linuxbrew/.linuxbrew/Cellar, HOMEBREW_REPOSITORY=/home/linuxbrew/.linuxbrew/Homebrew, HOMEBREW_NO_AUTO_UPDATE=1
- Goal of change: let root share the same Linuxbrew Cellar/kegs as user davec

## Concepts
- Linuxbrew
- Homebrew environment variables
- PATH configuration
- zsh startup files
- root shell init

## Files
- `/root/.startup/zsh/root/init.zsh`

_Importance: 4 · Confidence: 1_
