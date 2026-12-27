---
type: CommandRun
title: Himalaya CLI searched Gmail Spam folder
description: Terminal command listing recent spam emails via himalaya envelope search
resource: agentmemory://observation/obs_my1lnb9y_26bb38fffd00
tags: ["himalaya CLI", "Gmail IMAP", "email spam analysis", "terminal command execution", "commandrun"]
timestamp: 2026-12-24T13:30:35.350899+00:00
source: agentmemory
session_id: local-fab192e613ee4aae70104c0acd224cbd0b3139cb7ca8494d11afec7e74fb5394
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to search the Gmail Spam folder for messages after 2026-12-22. The query returned 8 spam emails from 2026-12-23, including promotional content from Candy AI, loan offers from SpeedyLoan, and a Chime support notice. The command completed successfully with exit code 0 and no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail -m "[Gmail]/Spam" -s 25 "after 2026-12-22 order by date desc"
- Search returned 8 spam emails dated 2026-12-23 from senders including Candy AI, SpeedyLoan, Chime Account Support, Aquamacs devel, CreatorFrames.com, and Shanel Emmerich
- Command executed successfully: exit_code 0, duration 1048ms, no error
- Task ID: cron:4146a8cc1cca:b7bbd7fcde284e80928180eee0157094

## Concepts
- himalaya CLI
- Gmail IMAP
- email spam analysis
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
