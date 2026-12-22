---
type: CommandRun
title: himalaya CLI email search in Gmail Spam folder
description: Terminal command listing Gmail spam emails after 2026-12-19
resource: agentmemory://observation/obs_mxxl0s4u_4898905edc8a
tags: ["himalaya email CLI", "Gmail spam folder search", "envelope search", "commandrun"]
timestamp: 2026-12-21T18:01:59.406443+00:00
source: agentmemory
session_id: local-6caadfdfc1f2b9fa35d06f91a64a835a50913c55649c798f2a032cfc032c51c3
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to interact with Gmail via the himalaya CLI. The folder list subcommand is unsupported, but envelope search successfully retrieved 10 spam messages from the [Gmail]/Spam folder after 2026-12-19, showing subjects, senders, dates, and sizes in a table format.

## Facts
- himalaya binary located at /opt/homebrew/bin/himalaya
- Account configured: gmail
- `himalaya folder list --account gmail` failed: unrecognized subcommand 'folder'
- `himalaya envelope search --account gmail -m "[Gmail]/Spam" --page-size 50 after 2026-12-19` succeeded with exit code 0
- Spam folder path format: [Gmail]/Spam
- 10 spam emails retrieved dated 2026-12-19 to 2026-12-21
- Senders include SpeedyLoan, Google Cloud, AdultFriendFinder, Candy AI, DMARC reports from noreply-dmarc-support@google.com
- Command duration: 1971ms, task_id: cron:4146a8cc1cca:bece2bb11b444fd58ab9292882183b7b

## Concepts
- himalaya email CLI
- Gmail spam folder search
- envelope search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
