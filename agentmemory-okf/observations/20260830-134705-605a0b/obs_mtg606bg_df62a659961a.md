---
type: FileRead
title: Read main ZSH configuration file
description: /Users/davec/.startup/zsh/init.zsh
resource: agentmemory://observation/obs_mtg606bg_df62a659961a
tags: ["ZSH configuration", "shell startup files", "dotfiles", "OS-specific sourcing", "fileread"]
timestamp: 2026-08-30T18:50:42.553787+00:00
source: agentmemory
session_id: 20260830_134705_605a0b
importance: 3
confidence: 1
---
# Summary

Read the main ZSH startup configuration that orchestrates sourcing of debug utilities, common config, OS-specific config (Linux/Darwin), and local overrides. It manages SHLVL for debug logging and ensures the ZSH cache directory exists. This is the central entry point for the user's dotfiles shell setup.

## Facts
- File is the main ZSH config, sourced by ~/.zshrc, 28 lines / 1008 bytes
- Sources debug utilities from ~/.startup/zsh/common/debug.zsh before any echoIfDebug calls
- Sets ZSH_CACHE_DIR with XDG_CACHE_HOME fallback to $HOME/.cache/zsh and creates the directory
- Sources common init from ~/.startup/zsh/common/init.zsh
- Uses case on uname -s to source Linux* or Darwin* OS-specific init files
- Sources ~/.zshrc.local if it exists for local overrides
- Increments/decrements SHLVL around a debug echo statement

## Concepts
- ZSH configuration
- shell startup files
- dotfiles
- OS-specific sourcing

## Files
- `/Users/davec/.startup/zsh/init.zsh`

_Importance: 3 · Confidence: 1_
