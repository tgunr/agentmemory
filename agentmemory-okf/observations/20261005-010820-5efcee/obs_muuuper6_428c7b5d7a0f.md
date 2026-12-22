---
type: CommandRun
title: Inspected sheldon plugin config for autojump
description: User ran ls and grep to locate autojump plugin configuration in shell dotfiles
resource: agentmemory://observation/obs_muuuper6_428c7b5d7a0f
tags: ["sheldon plugin manager", "autojump shell plugin", "zsh dotfiles configuration", "commandrun"]
timestamp: 2026-10-05T06:10:39.472317+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 3
confidence: 1
---
# Summary

The agent inspected the sheldon plugin manager configuration to determine how autojump is installed. It confirmed autojump is managed via sheldon's plugins.toml referencing the wting/autojump GitHub repository, rather than being sourced directly in zsh dotfiles.

## Facts
- ~/.config/sheldon/ exists and contains plugins.toml (965 bytes, owned by davec:staff)
- autojump is configured in /Users/davec/.config/sheldon/plugins.toml at lines 27-28 as [plugins.autojump] with github = "wting/autojump"
- No autojump references found in ~/.zshrc, ~/.zprofile, or ~/.zshenv

## Concepts
- sheldon plugin manager
- autojump shell plugin
- zsh dotfiles configuration

## Files
- `/Users/davec/.config/sheldon/plugins.toml`

_Importance: 3 · Confidence: 1_
