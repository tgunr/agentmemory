---
type: CommandRun
title: Check Cloud Storage Usage
description: Running du command to estimate disk usage of iCloud/CloudStorage
resource: agentmemory://observation/obs_mxohyt43_577208fc0f9c
tags: ["disk usage", "SSH tunnel failure", "shell script parse error", "autojump", "commandrun"]
timestamp: 2026-12-15T09:26:32.931365+00:00
source: agentmemory
session_id: local-53ba8f631e7993a6608042dbaaf54b81784c0ef897ae9637ba3f66aabf20116f
importance: 3
confidence: 1
---
# Summary

The system executed a command to measure the disk usage of cloud storage directories. While the command completed, the output revealed underlying environment issues including a failed SSH tunnel and a shell script parse error in autojump.

## Facts
- CloudStorage directory size: 824K
- Mobile Documents directory size: 1.6G
- SSH tunnel setup failed for port 22223
- autojump.zsh contains a parse error near '()'
- OS: macOS 27.0

## Concepts
- disk usage
- SSH tunnel failure
- shell script parse error
- autojump

## Files
- `/Users/davec/.local/share/sheldon/repos/github.com/wting/autojump/bin/autojump.zsh`

_Importance: 3 · Confidence: 1_
