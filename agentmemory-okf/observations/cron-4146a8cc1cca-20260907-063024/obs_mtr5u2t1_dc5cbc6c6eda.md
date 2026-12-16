---
type: CommandRun
title: Failed Himalaya email search query
description: Attempted to list envelope emails by date
resource: agentmemory://observation/obs_mtr5u2t1_dc5cbc6c6eda
tags: ["CLI argument parsing", "email search syntax", "himalaya CLI", "commandrun"]
timestamp: 2026-09-07T11:31:25.989380+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_063024
importance: 2
confidence: 1
---
# Summary

The attempt to filter emails using the --date flag failed because the himalaya CLI parser does not recognize that specific flag format. The user needs to use the correct query syntax (e.g., 'date', 'after', or 'before') instead of the CLI flag.

## Facts
- Command used: himalaya envelope list --account default --folder INBOX --date 2026-09-07
- Error: parser failed to recognize the --date flag format
- Expected syntax includes keywords like date, before, after, from, to, subject, body, flag

## Concepts
- CLI argument parsing
- email search syntax
- himalaya CLI

_Importance: 2 · Confidence: 1_
