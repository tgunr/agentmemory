---
type: discovery
title: himalaya envelope list rejects numeric arg "5" as invalid search query
description: Attempted to read an INBOX envelope via positional number; CLI parsed it as a filter expression
resource: agentmemory://observation/obs_mtctat3t_52c37b099dc7
tags: ["himalaya CLI", "email envelope listing", "search query parser", "PIPESTATUS exit code masking", "CLI 参数解析", "discovery"]
timestamp: 2026-08-28T10:31:45.110992+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260828_053045
importance: 3
confidence: 1
---
# Summary

A read attempt using `himalaya envelope list --folder INBOX 5` failed because the bare `5` was interpreted as a search query filter rather than a count or message ID. The available query keywords are not/before/after/date/from/to/subject/body/flag or nested filters, so listing must use the proper paging flag (e.g. --page-size) and message bodies require the `message read`/`message show` subcommand. Also note the pipeline's PIPESTATUS masked the non-zero exit.

## Facts
- Command run: `himalaya envelope list --folder INBOX 5`, piped to `head -40`
- Error: cannot parse search emails query `5`
- Parser expects one of: `not`, `date`, `before`, `after`, `from`, `to`, `subject`, `body`, `flag`, or a nested filter — not a bare message index
- Reported exit code was 0 because `${PIPESTATUS[0]}` was echoed after the pipeline, masking the real failure
- himalaya must be told page size / listing options differently; there is no positional "N envelopes" argument

## Concepts
- himalaya CLI
- email envelope listing
- search query parser
- PIPESTATUS exit code masking
- CLI 参数解析

_Importance: 3 · Confidence: 1_
