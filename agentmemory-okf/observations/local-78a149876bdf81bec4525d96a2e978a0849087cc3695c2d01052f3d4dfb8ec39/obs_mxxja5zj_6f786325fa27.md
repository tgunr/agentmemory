---
type: discovery
title: ZSH dotfiles structure and loading mechanism discovered
description: Inspected ~/.startup/zsh/init.zsh, env files, and shell rc loading
resource: agentmemory://observation/obs_mxxja5zj_6f786325fa27
tags: ["ZSH dotfiles", "shell configuration loading", "macOS zsh config", "zshenv zshrc symlink", "discovery"]
timestamp: 2026-12-21T17:13:18.031972+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the ZSH configuration at /Users/davec/.startup/zsh/. The output revealed that .zshrc is a symlink into the dotfiles repo, .zshenv is a plain file, and init.zsh orchestrates loading by sourcing debug utilities, setting up a cache directory, loading common and OS-specific config, and applying local overrides. This maps the shell initialization architecture for the user's macOS environment.

## Facts
- ~/.zshrc is a symlink to .startup/.zshrc (15 bytes, created 2025-06-27)
- ~/.zshenv is a regular file owned by davec (869 bytes, modified Nov 9 21:15)
- init.zsh sources $HOME/.startup/zsh/common/debug.zsh first, then sets ZSH_CACHE_DIR and creates it
- init.zsh sources common/init.zsh, then OS-specific init.zsh (linux or darwin based on uname -s), then ~/.zshrc.local if present
- common/ directory contains: aliases.zsh, debug.zsh, env.zsh, file_utils.zsh, functions.zsh, git.zsh, init.zsh, keys-text.zsh, mcp_servers.zsh, memory-search.zsh, prompt.zsh, sync-startup.zsh, terminal.zsh, zfs.zsh, plus git hooks and a launchd plist
- darwin/ directory contains: aliases.zsh, env.zsh, init.zsh, plus a memory-sync launchd plist
- User is davec on Darwin (macOS); command exited 0 with no errors

## Concepts
- ZSH dotfiles
- shell configuration loading
- macOS zsh config
- zshenv zshrc symlink

## Files
- `/Users/davec/.startup/zsh/init.zsh`
- `/Users/davec/.zshrc`
- `/Users/davec/.zshenv`
- `/Users/davec/.startup/zsh/common/`
- `/Users/davec/.startup/zsh/darwin/`

_Importance: 4 · Confidence: 1_
