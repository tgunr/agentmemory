---
type: CommandRun
title: Himalaya email search fails with 'unseen' query
description: Searched unseen emails on default and gmail accounts via terminal
resource: agentmemory://observation/obs_mxzmx1hu_dc07c3a3339e
tags: ["himalaya CLI email search syntax", "email envelope search query parsing", "commandrun"]
timestamp: 2026-12-23T04:30:36.498558+00:00
source: agentmemory
session_id: local-84feabe26f761f2572d6174ea321f96b60a6b2bed2db5e61e82b8f15bf31d5f5
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to search for unseen emails using himalaya on two accounts (default and gmail). The query term `unseen` is not supported by himalaya's envelope search parser, which requires specific filter keywords like `from`, `subject`, `flag`, etc. Both searches failed with the same parse error, though the overall command exit code was 0.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default --page-size 50 'unseen' and same for gmail account
- Error: cannot parse search emails query `unseen`; himalaya expects `not`, `date`, `after`, `from`, `to`, `subject`, `body`, `flag`, or nested filter
- Both default and gmail accounts returned identical parse errors
- Exit code was 0 despite himalaya errors; duration 1430ms
- Task ID: cron:4146a8cc1cca:dc186ad8f37945b99bb07ec80d7a0cf4

## Concepts
- himalaya CLI email search syntax
- email envelope search query parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
