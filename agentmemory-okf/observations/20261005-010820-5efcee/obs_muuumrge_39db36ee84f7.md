---
type: FileRead
title: Read autojump.zsh shell script
description: Examining autojump shell function implementations
resource: agentmemory://observation/obs_muuumrge_39db36ee84f7
tags: ["shell script", "zsh", "autojump", "command-line utility", "fileread"]
timestamp: 2026-10-05T06:08:35.963261+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 2
confidence: 1
---
# Summary

The user is inspecting the implementation of the autojump shell script. The code reveals how the jc and jo helper functions interact with the core autojump command and the OS file manager.

## Facts
- The script defines a jc() function for jumping to child directories.
- The script defines a jo() function to open autojump results in a file browser.
- jo() uses xdg-open on Linux and open on macOS (darwin).
- jc() calls j $(pwd) if the first argument is not a flag.

## Concepts
- shell script
- zsh
- autojump
- command-line utility

## Files
- `/Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh`

_Importance: 2 · Confidence: 1_
