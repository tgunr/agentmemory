---
type: CommandRun
title: himalaya envelope list rejects --folder flag
description: Terminal command attempted folder-scoped email listing with unsupported argument
resource: agentmemory://observation/obs_mxza229w_2034c67e2e1a
tags: ["himalaya email CLI", "envelope list", "command-line email client", "commandrun"]
timestamp: 2026-12-22T22:30:35.780198+00:00
source: agentmemory
session_id: local-3ba52f5366f25a8e09db7c54eb08562b1b2d7e72288cb8da53053092e6d9eff9
importance: 4
confidence: 1
---
# Summary

A terminal command used himalaya's envelope list subcommand with a --folder flag to enumerate messages in specific Junk/Spam folders, but the flag is unsupported; only --account is accepted. The folder-scoped queries failed with usage errors, while the unfiltered gmail listing succeeded and displayed recent message headers including Hermes Agent threads, Plex security notices, and newsletters.

## Facts
- Ran himalaya envelope list for accounts default and gmail with --folder flag targeting Junk, Spam, and [Gmail]/Spam folders
- himalaya envelope list does not accept --folder; usage is himalaya envelope list --account <NAME>
- Folder queries returned error: unexpected argument '--folder' found for default Junk, default Spam, and gmail [Gmail]/Spam
- Unfiltered gmail envelope list (--page-size 60) succeeded, showing email headers including Hermes Agent replies, Plex sign-in, Quora, Shapr3D, and news items
- Command duration 896ms, tool status ok, task id cron:4146a8cc1cca:47eb6d5524c74ab3992ea2035cfe43c9

## Concepts
- himalaya email CLI
- envelope list
- command-line email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
