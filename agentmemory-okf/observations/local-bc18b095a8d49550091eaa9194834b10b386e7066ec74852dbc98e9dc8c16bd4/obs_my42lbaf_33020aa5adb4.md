---
type: CommandRun
title: Himalaya envelope search failed due to misplaced --page-size flag
description: Cron task email search query parsing error
resource: agentmemory://observation/obs_my42lbaf_33020aa5adb4
tags: ["himalaya CLI", "email envelope search", "query parsing", "CLI flag placement", "commandrun"]
timestamp: 2026-12-26T07:00:27.879021+00:00
source: agentmemory
session_id: local-bc18b095a8d49550091eaa9194834b10b386e7066ec74852dbc98e9dc8c16bd4
importance: 4
confidence: 1
---
# Summary

The himalaya CLI search command failed because --page-size 60 was appended after the closing quote in the shell invocation but the resulting query string still included it. The fix is to ensure --page-size is passed as a separate CLI flag outside the quoted query, e.g. --account default 'after 2026-12-25' --page-size 60 with the flag recognized by the CLI rather than embedded in the query.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default 'after 2026-12-25' --page-size 60
- Error: cannot parse search emails query `after 2026-12-25 --page-size 60`
- The --page-size 60 argument ended up inside the quoted query string, making the parser interpret `--page-size` as part of the filter expression
- Parser expected a space between filters, `and`, `or`, or end of input after `after 2026-12-25`, but found `-`
- exit_code 0 (himalaya printed error to stdout/stderr but process exited cleanly)

## Concepts
- himalaya CLI
- email envelope search
- query parsing
- CLI flag placement

_Importance: 4 · Confidence: 1_
