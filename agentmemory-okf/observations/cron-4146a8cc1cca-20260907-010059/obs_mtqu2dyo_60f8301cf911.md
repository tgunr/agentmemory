---
type: CommandRun
title: Failed Himalaya envelope search command
description: Attempting to list emails from inbox for a specific date
resource: agentmemory://observation/obs_mtqu2dyo_60f8301cf911
tags: ["CLI parsing error", "himalaya CLI", "email search syntax", "commandrun"]
timestamp: 2026-09-07T06:01:58.318438+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_010059
importance: 3
confidence: 1
---
# Summary

An attempt was made to list emails for 2026-09-07 using the himalaya CLI with sorting and JSON output flags. The CLI parser rejected the query syntax, specifically failing to differentiate between search terms and sort/output flags.

## Facts
- Command used: himalaya envelope list --account default --folder INBOX 'date 2026-09-07' order by date desc -s 20 -o json
- The command failed due to a parsing error in the search query
- Error message: found - expected space between sorters, `date`, `from`, `to`, or `subject`

## Concepts
- CLI parsing error
- himalaya CLI
- email search syntax

_Importance: 3 · Confidence: 1_
