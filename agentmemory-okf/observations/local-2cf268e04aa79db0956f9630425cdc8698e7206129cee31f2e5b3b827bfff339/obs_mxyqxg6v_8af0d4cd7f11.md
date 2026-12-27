---
type: CommandRun
title: Terminal check of bin directories and yt-dlp availability
description: post_tool_call hook output from terminal command execution
resource: agentmemory://observation/obs_mxyqxg6v_8af0d4cd7f11
tags: ["terminal command execution", "yt-dlp", "shell symlink", "file existence check", "commandrun"]
timestamp: 2026-12-22T13:35:07.831772+00:00
source: agentmemory
session_id: local-2cf268e04aa79db0956f9630425cdc8698e7206129cee31f2e5b3b827bfff339
importance: 3
confidence: 1
---
# Summary

A terminal command inspected several directories under /Users/davec and attempted to run yt-dlp --version. It confirmed /Users/davec/.local/bin exists but yt-dlp is not installed there, and that /Users/davec/bin and /Users/davec/scripts are symlinks. The yt-dlp invocation failed but the overall command chain returned exit code 0.

## Facts
- /Users/davec/.local/bin exists as a directory owned by davec:staff
- /Users/davec/bin is a symlink to usr/bin
- /Users/davec/scripts is a symlink to sources/Scripts
- /Users/davec/bin contains: __pycache__, 256colors2.pl, abuse-mail, addheader, addheader-local, addheader-network, addofheader.pl, addofheader.sh, advent, affscrape
- /Users/davec/.local/bin/yt-dlp does not exist; yt-dlp --version failed with "No such file or directory"
- Command exit code was 0 despite the yt-dlp failure; status ok, duration 1350ms

## Concepts
- terminal command execution
- yt-dlp
- shell symlink
- file existence check

## Files
- `/Users/davec/.local/bin`
- `/Users/davec/bin`
- `/Users/davec/scripts`

_Importance: 3 · Confidence: 1_
