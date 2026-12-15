---
type: CommandRun
title: Analyze shell startup performance and configuration
description: Investigating shell environment and startup latency
resource: agentmemory://observation/obs_mvatvntx_8e20737e64c9
tags: ["shell startup latency", "zsh configuration", "symlinked dotfiles", "interactive vs non-interactive shell", "commandrun"]
timestamp: 2026-10-16T10:31:50.369808+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 4
confidence: 1
---
# Summary

The user executed diagnostic commands to inspect shell configuration files and measure startup latency. There is a significant delta (2 seconds) between interactive and non-interactive login shell startup times, likely due to profile loading or background processes like the SSH tunnel.

## Facts
- Current shell is /bin/zsh
- Shell configuration files (.bash_profile, .bashrc, .zprofile, .zshrc) are symlinked to a .startup directory
- Login shell startup (zsh -l -i) takes approximately 2.30 seconds of real time
- Non-interactive login shell (zsh -l -c) takes approximately 0.23 seconds of real time
- An SSH tunnel is active (PID: 75074) during login shell initialization

## Concepts
- shell startup latency
- zsh configuration
- symlinked dotfiles
- interactive vs non-interactive shell

## Files
- `~/.zshrc`
- `~/.zprofile`
- `~/.zshenv`
- `~/.bash_profile`
- `~/.bashrc`

_Importance: 4 · Confidence: 1_
