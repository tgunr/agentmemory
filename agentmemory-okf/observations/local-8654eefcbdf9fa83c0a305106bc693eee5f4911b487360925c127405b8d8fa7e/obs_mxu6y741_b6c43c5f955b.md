---
type: CommandRun
title: Verified directory paths for agentmemory and data
description: Terminal check of /home/davec/agentmemory and symlinked /home/davec/data
resource: agentmemory://observation/obs_mxu6y741_b6c43c5f955b
tags: ["filesystem path verification", "symlink resolution", "ls -ld", "readlink -f", "commandrun"]
timestamp: 2026-12-19T09:04:45.697726+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 2
confidence: 1
---
# Summary

A terminal command confirmed the filesystem layout around the agentmemory project: the agentmemory directory is a real directory at /home/davec/agentmemory, while /home/davec/data is a symlink to /alpha/data. This establishes the actual storage paths needed for subsequent file operations or memory tool configuration.

## Facts
- /home/davec/agentmemory exists as a directory owned by davec, 43 bytes link count, dated Jul 2 16:32
- readlink -f resolves /home/davec/agentmemory to /home/davec/agentmemory (no symlink, canonical path equals itself)
- /home/davec/data is a symlink (lrwxrwxrwx, 11 chars) pointing to /alpha/data, created Dec 19 01:59
- Command exited with code 0 and no error output; all three checks succeeded

## Concepts
- filesystem path verification
- symlink resolution
- ls -ld
- readlink -f

## Files
- `/home/davec/agentmemory`
- `/home/davec/data`
- `/alpha/data`

_Importance: 2 · Confidence: 1_
