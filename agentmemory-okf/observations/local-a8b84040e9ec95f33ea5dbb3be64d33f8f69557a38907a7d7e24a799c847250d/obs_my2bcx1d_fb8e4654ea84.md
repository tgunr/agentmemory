---
type: CommandRun
title: Himalaya email CLI folder inspection failed due to unsupported argument
description: Terminal command attempted to list iCloud/Gmail junk folders using himalaya
resource: agentmemory://observation/obs_my2bcx1d_fb8e4654ea84
tags: ["himalaya email CLI", "command-line folder listing", "iCloud", "Gmail", "commandrun"]
timestamp: 2026-12-25T01:30:20.353515+00:00
source: agentmemory
session_id: local-a8b84040e9ec95f33ea5dbb3be64d33f8f69557a38907a7d7e24a799c847250d
importance: 2
confidence: 1
---
# Summary

A terminal command was executed to inspect junk/spam folders in an email account via the himalaya CLI. The envelope list subcommand was invoked with an unsupported --folder flag, causing a usage error, while the folder list command returned no matching junk/spam/trash folders. The observation matters because it documents the correct himalaya CLI syntax and indicates no obvious junk folders were listed under the default account.

## Facts
- Command ran at 2026-12-25T01:30:20.353515+00:00 via terminal tool, task_id cron:4146a8cc1cca:420240694a4047909587d92fb1bca5c7
- himalaya binary located at /opt/homebrew/bin/himalaya, account name is "default"
- himalaya envelope list does not support --folder argument; usage is: himalaya envelope list --account <NAME>
- First command failed with: error: unexpected argument '--folder' found
- Second command (himalaya folder list --account default | grep -i -E "junk|spam|trash") produced no visible matching folder output
- Overall tool call exit_code was 0, is_error false, duration 227ms

## Concepts
- himalaya email CLI
- command-line folder listing
- iCloud
- Gmail

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
