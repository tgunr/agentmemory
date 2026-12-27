---
type: CommandRun
title: Inspected ~/.startup/zsh directory and zsh config sourcing
description: post_tool_call hook output, terminal command exited with code 1
resource: agentmemory://observation/obs_mxxj9z78_f3bc309e2820
tags: ["zsh startup", "shell configuration", "dotfiles", "commandrun"]
timestamp: 2026-12-21T17:13:09.236184+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the ~/.startup/zsh directory structure and searched zsh configuration files for references to it. The directory exists with subdirectories (common, darwin, init.zsh, linux, root), but no zsh config files source it, and reading a sample entry produced no output. The command exited with code 1, indicating the investigative lookup did not find active usage of this startup directory.

## Facts
- Command: ls ~/.startup/zsh | head -20; grep -rln "startup/zsh\|\.startup" ~/.zshrc ~/.zshenv ~/.zprofile ~/.zlogin; head -20 ~/.startup/zsh/$(ls ~/.startup/zsh | head -1)
- ~/.startup/zsh contains entries: common, darwin, init.zsh, linux, root
- No zshrc/zshenv/zprofile/zlogin files reference startup/zsh or .startup (grep returned empty)
- Sample entry output was empty
- Exit code: 1, status: error, is_error: true, duration_ms: 678

## Concepts
- zsh startup
- shell configuration
- dotfiles

## Files
- `~/.startup/zsh`
- `~/.zshrc`
- `~/.zshenv`
- `~/.zprofile`
- `~/.zlogin`

_Importance: 4 · Confidence: 1_
