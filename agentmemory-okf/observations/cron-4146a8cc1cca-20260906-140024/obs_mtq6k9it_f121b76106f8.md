---
type: Error
title: Himalaya email search query rejected because CLI flags were parsed into the query
description: Listing envelopes dated 2026-09-06 for the default account failed with a query parse error
resource: agentmemory://observation/obs_mtq6k9it_f121b76106f8
tags: ["Himalaya CLI", "email search query", "CLI argument parsing", "envelope listing", "query syntax error", "pagination flags", "error"]
timestamp: 2026-09-06T19:04:01.578766+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_140024
importance: 3
confidence: 1
---
# Summary

The attempt to list emails from 2026-09-06 in the default Himalaya account failed because the query parser treated the trailing options (--page-size 50 --page 1) as part of the search expression, rejecting the `-` where it expected an `and`, `or`, or end of input. Even though the process exit code was 0, the output contains a parse error and no envelope results. The command must be adjusted so pagination flags are not merged into the quoted search query (for example, by placing/handling them according to the installed Himalaya CLI's argument syntax).

## Facts
- Command: himalaya envelope list --account default 'date 2026-09-06' --page-size 50 --page 1
- Himalaya parsed the full remaining text as the search query: `date 2026-09-06 --page-size 50 --page 1`
- Error: cannot parse search emails query at query:1:17 — found `-` expected `and`, `or`, or end of input
- The `-` at column 17 is from the `--page-size` option, indicating pagination flags were consumed as part of the query expression rather than as command options
- Timeout was 30; reported exit_code 0 and error null despite the error text in output

## Concepts
- Himalaya CLI
- email search query
- CLI argument parsing
- envelope listing
- query syntax error
- pagination flags

_Importance: 3 · Confidence: 1_
