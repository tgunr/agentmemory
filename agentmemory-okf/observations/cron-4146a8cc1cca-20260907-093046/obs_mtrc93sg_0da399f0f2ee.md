---
type: CommandRun
title: Himalaya email list command failed on query syntax
description: --folder INBOX was placed after the date query, which the parser rejected
resource: agentmemory://observation/obs_mtrc93sg_0da399f0f2ee
tags: ["himalaya CLI", "email search query syntax", "IMAP folder selection", "CLI argument parsing", "commandrun"]
timestamp: 2026-09-07T14:31:04.812964+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_093046
importance: 3
confidence: 1
---
# Summary

The himalaya CLI rejected the envelope list invocation because the query string included `--folder INBOX` after `date 2026-09-07`, which the search parser interpreted as part of the query and expected an `and`/`or` operator instead. The folder option is likely being consumed incorrectly or the flag placement/order is invalid, so the query needs restructure (e.g., placing --folder before query or using the IMAP folder syntax). This is a routine syntax issue, not a mail access failure.

## Facts
- Command: himalaya envelope list --account default date 2026-09-07 --folder INBOX 2>&1 | head -60
- Error: cannot parse search emails query `date 2026-09-07 --folder INBOX`
- Parser error at column 17: found --folder where it expected `and`, `or`, or end of input
- Exit code reported as 0 due to the pipe to head

## Concepts
- himalaya CLI
- email search query syntax
- IMAP folder selection
- CLI argument parsing

_Importance: 3 · Confidence: 1_
