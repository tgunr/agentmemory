---
type: CommandRun
title: himalaya envelope search fails on invalid date query
description: CLI email search with malformed date range
resource: agentmemory://observation/obs_my2pahcp_6f47fd309e54
tags: ["himalaya CLI", "email envelope search", "date query syntax", "gmail automation", "commandrun"]
timestamp: 2026-12-25T08:00:21.337402+00:00
source: agentmemory
session_id: local-c2194438df1fdb146ec891c7f2e810af0b357faa2c4f483f72340c60e306dc5e
importance: 4
confidence: 1
---
# Summary

A himalaya CLI command to search Gmail envelopes failed because the date query `date 2026-12-23..` was malformed. The CLI expected either a space after `date` or a valid date format, but received an incomplete range syntax. This matters because email date filtering requires correct query syntax for cron-based automation.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail --page-size 60 date 2026-12-23..
- Error: cannot parse search emails query `date 2026-12-23..`, expected space after `date` or date format after `date`
- Exit code: 0, wrapper status: ok, duration: 669ms
- Task ID: cron:4146a8cc1cca:d6f482df14584e0b82c8064fd45df3f5
- Tool call ID: call_478da28b80141960430fb6a7

## Concepts
- himalaya CLI
- email envelope search
- date query syntax
- gmail automation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
