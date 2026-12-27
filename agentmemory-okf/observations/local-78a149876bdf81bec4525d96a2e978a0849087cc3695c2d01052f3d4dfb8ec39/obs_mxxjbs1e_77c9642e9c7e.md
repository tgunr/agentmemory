---
type: FileRead
title: Read Warp shell workaround config file .zshrc.local
description: User zsh local config for Warp terminal initialization bug fix
resource: agentmemory://observation/obs_mxxjbs1e_77c9642e9c7e
tags: ["zsh configuration", "Warp terminal shell initialization", "shell environment variables", "fileread"]
timestamp: 2026-12-21T17:14:33.266697+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 3
confidence: 1
---
# Summary

Read the contents of /Users/davec/.zshrc.local, which is a zsh configuration file sourced after .zshrc. It contains workarounds for Warp terminal's shell initialization bugs, including quote escaping issues, variable cleanup, WARP_BOOTSTRAPPED re-export, and zsh option configuration for Warp subshells.

## Facts
- File path: /Users/davec/.zshrc.local
- File size: 964 bytes, 24 lines, not truncated
- File contains workaround for Warp shell initialization quote escaping bug
- Unsets _hostname, _user, _msg variables if Warp initialization partially failed
- Re-exports WARP_BOOTSTRAPPED to prevent re-initialization
- Configures HIST_IGNORE_SPACE and ZLE options for Warp subshells
- References alias `hj` defined in ~/.startup/zsh/darwin/aliases.zsh

## Concepts
- zsh configuration
- Warp terminal shell initialization
- shell environment variables

## Files
- `/Users/davec/.zshrc.local`

_Importance: 3 · Confidence: 1_
