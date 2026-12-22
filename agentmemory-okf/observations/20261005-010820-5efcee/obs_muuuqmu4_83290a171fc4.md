---
type: CommandRun
title: Sheldon plugin manager configuration inspected
description: Terminal command checked sheldon binary, plugins.toml, and autojump repo state
resource: agentmemory://observation/obs_muuuqmu4_83290a171fc4
tags: ["Sheldon plugin manager", "zsh plugins", "plugins.toml", "autojump", "commandrun"]
timestamp: 2026-10-05T06:11:36.601156+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 4
confidence: 1
---
# Summary

An investigation command confirmed Sheldon is the active zsh plugin manager, sourced from the user's zshrc, with autojump among its managed plugins. The autojump plugin uses bin directory application for both PATH and source, and its vendored repo shows recent maintenance commits.

## Facts
- Sheldon 0.8.5 installed at /opt/homebrew/bin/sheldon, built with rustc 1.89.0
- Shell sources sheldon via `eval "$(sheldon source)"` in /Users/davec/.startup/.zshrc line 506
- plugins.toml at ~/.config/sheldon/plugins.toml manages 5 plugins: zsh-defer, base16-shell, zsh-autosuggestions, autojump, zsh-syntax-highlighting
- autojump plugin configured with github="wting/autojump", dir="bin", apply=["PATH", "source"]
- autojump repo at ~/.local/share/sheldon/repos/github.com/wting/autojump has recent commits including "fix git clone url"

## Concepts
- Sheldon plugin manager
- zsh plugins
- plugins.toml
- autojump

## Files
- `~/.config/sheldon/plugins.toml`
- `/Users/davec/.startup/.zshrc`
- `~/.local/share/sheldon/repos/github.com/wting/autojump`

_Importance: 4 · Confidence: 1_
