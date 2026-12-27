---
type: CommandRun
title: Himalaya email search rejected invalid --folder query flag
description: Attempted to search Gmail INBOX after 2026-12-19 via terminal
resource: agentmemory://observation/obs_mxy6ec3y_777d484a84e4
tags: ["himalaya", "email CLI search", "command-line argument parsing", "commandrun"]
timestamp: 2026-12-22T04:00:23.758143+00:00
source: agentmemory
session_id: local-0642ac7123d73f632d861321f3f0333db3ba6f7aa95c5e8adb050a4ced389897
importance: 4
confidence: 1
---
# Summary

A terminal command using himalaya to search Gmail INBOX emails after 2026-12-19 failed because the --folder flag was placed inside the query argument. Himalaya's envelope search parser rejected --folder as an invalid query token, expecting date, from, subject, or other filter keywords. The outer wrapper reported success despite the CLI error being present in the tool output.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail --folder INBOX 'after 2026-12-19' --page-size 60 2>&1 | tail -60
- Error: cannot parse search emails query `--folder INBOX after 2026-12-19 --page-size 60`
- Himalaya parser expected `not`, `date`, `after`, `from`, `to`, `subject`, `body`, `flag`, or nested filter instead of `--folder`
- Tool output exit_code: 0; wrapper status: ok, is_error: false, duration_ms: 1907
- Task ID: cron:4146a8cc1cca:c9979828e46547079e747539d456ca59

## Concepts
- himalaya
- email CLI search
- command-line argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
