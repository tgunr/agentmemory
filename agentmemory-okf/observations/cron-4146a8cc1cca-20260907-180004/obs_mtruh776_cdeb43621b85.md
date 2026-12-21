---
type: Error
title: himalaya envelope thread rejects raw ID as search query
description: Bare envelope ID 112095 is not valid filter syntax for thread lookup
resource: agentmemory://observation/obs_mtruh776_cdeb43621b85
tags: ["himalaya CLI", "email thread query", "search query parser", "envelope ID", "command-line error handling", "error"]
timestamp: 2026-09-07T23:01:15.564596+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_180004
importance: 3
confidence: 1
---
# Summary

The agent tried to fetch the email thread for envelope ID 112095 via the himalaya CLI, but the thread subcommand parses its argument as a search filter rather than a bare numeric ID. The parser rejected `112095` and listed the valid filter keywords. A proper filter expression or a different command for reading by ID is needed.

## Facts
- Command run: himalaya envelope thread --account default 112095 2>&1 | tail -n 80
- Error returned: cannot parse search emails query `112095`
- Query parser expected one of: not, date, before, after, from, to, subject, body, flag, or nested filter
- Reported exit_code was 0 because the failure was masked by the pipe to tail

## Concepts
- himalaya CLI
- email thread query
- search query parser
- envelope ID
- command-line error handling

_Importance: 3 · Confidence: 1_
