---
type: Error
title: himalaya envelope thread rejects message ID as query
description: CLI argument parsed as search filter, not numeric message ID
resource: agentmemory://observation/obs_mtrhmei8_1f8d0c69eabd
tags: ["himalaya CLI", "envelope thread", "query parser error", "search emails query", "exit code masking via pipe", "error"]
timestamp: 2026-09-07T17:01:23.305274+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_120006
importance: 2
confidence: 1
---
# Summary

The himalaya CLI's `envelope thread` subcommand treated the bare numeric argument 112105 as a search query expression rather than a message ID, so the query parser failed. The piped grep swallowed the non-zero status, making exit_code appear 0. The command must be adjusted (e.g., correct positional/option for the ID or a valid filter syntax) before retrying.

## Facts
- Command run: himalaya envelope thread --account default 112105 2>&1 | grep -v "^20[0-9][0-9]-"
- Error: cannot parse search emails query `112105`
- Parser expected one of: `not`, `date`, `before`, `after`, `from`, `to`, `subject`, `body`, `flag`, or a nested filter
- Reported exit_code is 0 because output was piped through grep, masking the failure

## Concepts
- himalaya CLI
- envelope thread
- query parser error
- search emails query
- exit code masking via pipe

_Importance: 2 · Confidence: 1_
