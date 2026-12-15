---
type: CommandRun
title: Disk usage check and environment inspection
description: Ran du -sh on Developer folder and inspected system info
resource: agentmemory://observation/obs_mxohyrb3_24c0b1025791
tags: ["disk usage", "SSH tunneling", "shell parse error", "autojump", "commandrun"]
timestamp: 2026-12-15T09:26:30.591603+00:00
source: agentmemory
session_id: local-53ba8f631e7993a6608042dbaaf54b81784c0ef897ae9637ba3f66aabf20116f
importance: 3
confidence: 1
---
# Summary

The command was executed to check the size of the Developer directory. The output revealed significant disk usage in the Developer folder, a failed SSH tunnel establishment, and a shell syntax error in the autojump plugin.

## Facts
- ~/Library/Developer directory size is 51G
- macOS ProductVersion 27.0, Build 26A428
- SSH tunnel setup failed: remote port forwarding failed for listen port 22223
- autojump.zsh contains a parse error near `()` at line 85

## Concepts
- disk usage
- SSH tunneling
- shell parse error
- autojump

## Files
- `/Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh`
- `/Users/davec/Library/Developer`

_Importance: 3 · Confidence: 1_
