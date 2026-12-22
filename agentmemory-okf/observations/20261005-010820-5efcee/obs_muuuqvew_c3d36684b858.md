---
type: CommandRun
title: sheldon source output reveals autojump zsh integration
description: Listed autojump bin dir and ran sheldon source to inspect loaded plugins
resource: agentmemory://observation/obs_muuuqvew_c3d36684b858
tags: ["sheldon plugin manager", "autojump directory jumping", "zsh shell configuration", "PATH environment variable modification", "commandrun"]
timestamp: 2026-10-05T06:11:47.718209+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 4
confidence: 1
---
# Summary

A terminal command listed the installed autojump plugin directory and piped sheldon source through head. The output confirms autojump is added to PATH and its zsh integration is sourced via sheldon, alongside several other zsh plugins. This documents the shell environment setup relevant to directory jumping and plugin loading.

## Facts
- autojump plugin files are stored at ~/.local/share/sheldon/repos/github.com/wting/autojump/bin/ including autojump, autojump.zsh, autojump.bash, autojump.fish, autojump.tcsh, autojump.lua
- sheldon source output exports autojump/bin to PATH and sources autojump.zsh
- Other sheldon-loaded plugins include zsh-defer, base16-shell, zsh-autosuggestions, and zsh-syntax-highlighting
- User is "davec" on macOS, shell config managed by sheldon plugin manager

## Concepts
- sheldon plugin manager
- autojump directory jumping
- zsh shell configuration
- PATH environment variable modification

## Files
- `~/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh`
- `~/.local/share/sheldon/repos/github.com/wting/autojump/bin/`

_Importance: 4 · Confidence: 1_
