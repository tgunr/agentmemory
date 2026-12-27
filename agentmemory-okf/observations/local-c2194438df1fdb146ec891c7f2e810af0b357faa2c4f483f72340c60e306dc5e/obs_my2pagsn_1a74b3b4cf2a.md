---
type: CommandRun
title: Himalaya email search query parse error
description: Invalid date syntax in himalaya envelope search command
resource: agentmemory://observation/obs_my2pagsn_1a74b3b4cf2a
tags: ["Himalaya CLI", "email search query syntax", "command line argument parsing", "commandrun"]
timestamp: 2026-12-25T08:00:20.615562+00:00
source: agentmemory
session_id: local-c2194438df1fdb146ec891c7f2e810af0b357faa2c4f483f72340c60e306dc5e
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to search emails via the Himalaya CLI using an invalid date query syntax (`date 2026-12-23..`). Himalaya rejected the query, expecting either a space after `date` or a proper date format, though the wrapper reported exit code 0 and status ok.

## Facts
- Executed: cd ~ && /opt/homebrew/bin/himalaya envelope search --account default --page-size 60 date 2026-12-23.. 2>&1 | head -80
- Error: cannot parse search emails query `date 2026-12-23..`; expected space after `date` or date format after `date`
- Task ID: cron:4146a8cc1cca:d6f482df14584e0b82c8064fd45df3f5
- Tool call ID: call_43a500d75cb6572acbbdf432
- Exit code reported as 0 despite parse error output

## Concepts
- Himalaya CLI
- email search query syntax
- command line argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
