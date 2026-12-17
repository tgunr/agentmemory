---
type: FileRead
title: Read autojump.zsh script
description: Inspecting shell functions in autojump helper script
resource: agentmemory://observation/obs_mxqc5soz_10db38f24c06
tags: ["shell script", "zsh functions", "autojump", "cross-platform compatibility", "fileread"]
timestamp: 2026-12-16T16:19:33.635600+00:00
source: agentmemory
session_id: local-a230045dc6f2aec9fa517658b9c90c8a182754eea4ab720c11faab84771f5b35
importance: 2
confidence: 1
---
# Summary

The agent read a portion of the autojump.zsh script to understand how directory jumping and file opening are implemented. This provides insight into the command-line utility's shell integration and platform-specific logic.

## Facts
- File path: /Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh
- Contains shell functions: jc() for child directory jumping and jo() for opening autojump results in a file browser
- The jo() function handles cross-platform file opening using xdg-open (Linux), open (Darwin), and cygstart (Cygwin)
- The file is truncated; current read covers lines 60-109 of 125

## Concepts
- shell script
- zsh functions
- autojump
- cross-platform compatibility

## Files
- `/Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh`

_Importance: 2 · Confidence: 1_
