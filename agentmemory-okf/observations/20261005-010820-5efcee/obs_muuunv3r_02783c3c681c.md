---
type: FileRead
title: Read autojump.zsh shell integration script
description: /Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh
resource: agentmemory://observation/obs_muuunv3r_02783c3c681c
tags: ["zsh shell integration", "autojump directory navigation", "chpwd hook", "shell functions", "fileread"]
timestamp: 2026-10-05T06:09:27.348820+00:00
source: agentmemory
session_id: 20261005_010820_5efcee
importance: 3
confidence: 1
---
# Summary

The agent read the autojump.zsh configuration file, which integrates the autojump directory-jumping tool into zsh. The script configures user and Homebrew installation paths, sets up error logging with OS-specific locations, registers a chpwd hook to track visited directories, and defines j, jc, jo, and jco convenience functions for navigation. This file is managed by sheldon in a local plugin repository.

## Facts
- File contains 125 lines and is 2973 bytes
- Exports AUTOJUMP_SOURCED=1 to mark the script as sourced
- Prepends ~/.autojump/bin to PATH and ~/.autojump/functions to fpath if directories exist
- Adds Homebrew share/zsh/site-functions to fpath when brew is available
- Sets AUTOJUMP_ERROR_PATH to ~/Library/autojump/errors.log on Darwin, XDG_DATA_HOME/autojump/errors.log if set, otherwise ~/.local/share/autojump/errors.log
- Creates the error log parent directory with mkdir -p if missing
- Defines autojump_chpwd() function that runs autojump --add on directory changes via chpwd_functions
- Defines j(), jc(), jo(), and jco() shell functions for jumping to directories and opening them in file browsers

## Concepts
- zsh shell integration
- autojump directory navigation
- chpwd hook
- shell functions

## Files
- `/Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh`

_Importance: 3 · Confidence: 1_
