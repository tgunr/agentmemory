---
type: CommandRun
title: Inspected shell dotfiles and PATH configuration
description: Terminal command listing shell rc/profile files and their tails
resource: agentmemory://observation/obs_mtolu40t_5e0bbfc7f5f0
tags: ["shell dotfiles", "PATH environment variable", "symlinked config files", "Hermes Agent", "commandrun"]
timestamp: 2026-09-05T16:36:02.898825+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to inspect the user's shell configuration files. All four common dotfiles (.bash_profile, .profile, .zprofile, .zshrc) exist as symlinks to files in ~/.startup/. The zshrc references zoxide initialization, and zprofile adds ~/.local/bin to PATH for the Hermes Agent. This reveals the shell environment setup relevant to any agent configuration changes.

## Facts
- SHELL=/bin/bash
- ~/.bash_profile, ~/.profile, ~/.zprofile, and ~/.zshrc are all symlinks into ~/.startup/
- ~/.zshrc ends with a comment block about initializing zoxide via 'eval "$(zoxide init zsh)"'
- ~/.zprofile appends $HOME/.local/bin to PATH with comment "Hermes Agent — ensure ~/.local/bin is on PATH"
- User is davec on macOS (/Users/davec, staff group)

## Concepts
- shell dotfiles
- PATH environment variable
- symlinked config files
- Hermes Agent

## Files
- `/Users/davec/.zshrc`
- `/Users/davec/.zprofile`
- `/Users/davec/.bash_profile`
- `/Users/davec/.profile`

_Importance: 4 · Confidence: 1_
