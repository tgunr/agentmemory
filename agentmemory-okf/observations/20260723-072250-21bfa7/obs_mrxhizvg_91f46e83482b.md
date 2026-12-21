---
type: CommandRun
title: Read remote ZSH startup configs on pve via SSH
description: Inspected /root/.startup/zsh/linux/init.zsh and common/init.zsh
resource: agentmemory://observation/obs_mrxhizvg_91f46e83482b
tags: ["ZSH configuration", "shell startup files", "SSH remote inspection", "pyenv/nvm initialization", "shell history options", "compinit completion caching", "unified memory system", "MCP server configuration", "commandrun"]
timestamp: 2026-07-23T12:25:56.759588+00:00
source: agentmemory
session_id: 20260723_072250_21bfa7
importance: 4
confidence: 1
---
# Summary

An SSH command dumped the Linux and common ZSH init scripts from the remote host pve to understand its shell startup configuration. The scripts show a modular design: uid-aware config selection, per-tool initialization (pyenv, nvm, linuxbrew), aggressive history settings, and conditional sourcing of many common modules including a unified memory system and MCP server configuration. The output was truncated before the MCP server section finished.

## Facts
- Command: ssh pve.root "cat /root/.startup/zsh/linux/init.zsh; echo '==='; cat /root/.startup/zsh/common/init.zsh" (timeout 15s)
- linux/init.zsh branches on uid: if root, sources ~/.startup/zsh/root/init.zsh; otherwise sources linux/aliases.zsh plus pyenv, nvm, PATH ($HOME/.local/bin, /home/linuxbrew/.linuxbrew/bin), EDITOR=nano, DISPLAY=:0 fallback (preserving SSH X11), XDG_* vars
- linux/init.zsh sets PREV_SHLVL and __startup_completed=1, incrementing/decrementing SHLVL around sourcing to avoid nested shell recursion
- common/init.zsh configures history: HISTFILE=${ZSH_CACHE_DIR}/.zsh_history, HISTSIZE=10000, SAVEHIST=20000, HIST_STAMPS, extendedhistory/histignorealldups/histnofunctions/SHARE_HISTORY/APPEND_HISTORY/INC_APPEND_HISTORY
- common/init.zsh uses Emacs key bindings (bindkey -e) and compinit with per-host dump ${ZSH_CACHE_DIR}/.zcompdump-${HOST}; notes it was simplified from complex caching logic for maintainability
- common/init.zsh sources common/{aliases,functions,env,git,zfs,network,file_utils}.zsh and a unified memory system: sync-startup.zsh and memory-search.zsh (branch feature/unified-memory-sync)
- common/env.zsh is required for QDRANT_URL; an MCP servers config source line (common/mcp_serve...) appears at the truncated end
- Output was truncated, so remaining common/init.zsh content (MCP server config and beyond) was not captured

## Concepts
- ZSH configuration
- shell startup files
- SSH remote inspection
- pyenv/nvm initialization
- shell history options
- compinit completion caching
- unified memory system
- MCP server configuration

## Files
- `/root/.startup/zsh/linux/init.zsh`
- `/root/.startup/zsh/common/init.zsh`
- `/root/.startup/zsh/root/init.zsh`
- `/root/.startup/zsh/linux/env.zsh`
- `/root/.startup/zsh/linux/aliases.zsh`
- `/root/.startup/zsh/common/env.zsh`
- `/root/.startup/zsh/common/sync-startup.zsh`
- `/root/.startup/zsh/common/memory-search.zsh`

_Importance: 4 · Confidence: 1_
