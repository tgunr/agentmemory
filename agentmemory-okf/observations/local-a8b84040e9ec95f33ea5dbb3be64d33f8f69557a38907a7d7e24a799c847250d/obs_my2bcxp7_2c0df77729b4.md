---
type: CommandRun
title: Himalaya envelope commands fail due to invalid flags
description: Terminal command attempting Gmail spam and iCloud unread searches
resource: agentmemory://observation/obs_my2bcxp7_2c0df77729b4
tags: ["himalaya CLI", "email envelope commands", "command-line flag parsing", "commandrun"]
timestamp: 2026-12-25T01:30:21.211521+00:00
source: agentmemory
session_id: local-a8b84040e9ec95f33ea5dbb3be64d33f8f69557a38907a7d7e24a799c847250d
importance: 3
confidence: 1
---
# Summary

A terminal command was run to list Gmail spam messages and search iCloud unread INBOX using the himalaya CLI. Both invocations failed: --folder is unsupported by envelope list, and --page-size was incorrectly concatenated into the search query string. Despite the errors, the wrapper tool reported success.

## Facts
- himalaya envelope list --account gmail --folder "[Gmail]/Spam" --page-size 8 failed: unexpected argument '--folder'
- himalaya envelope search --account default "not flag seen" --page-size 10 failed: query parser treated --page-size as part of the search expression
- Both subcommands returned non-zero concepts but exit_code was 0; tool call status was ok with 811ms duration
- Tool call ID: call_925c91d739b7b136dfe2c097; task ID: cron:4146a8cc1cca:420240694a4047909587d92fb1bca5c7

## Concepts
- himalaya CLI
- email envelope commands
- command-line flag parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
