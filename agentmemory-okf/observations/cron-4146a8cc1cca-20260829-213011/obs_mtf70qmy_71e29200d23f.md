---
type: Error
title: himalaya envelope list failed: --output json swallowed into search query
description: Retried 3 times; all attempts exit 0 with 0 bytes output and repeated query parse error
resource: agentmemory://observation/obs_mtf70qmy_71e29200d23f
tags: ["himalaya CLI", "CLI flag ordering", "email envelope listing", "search query parsing", "exit code masking errors", "retry loop", "邮件命令行检索", "error"]
timestamp: 2026-08-30T02:31:22.326235+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_213011
importance: 4
confidence: 1
---
# Summary

The agent attempted to list himalaya email envelopes newer than 2026-08-29 for the default account as JSON, retrying three times with 2s sleeps. Every attempt failed because `--output json` was placed after the search query and got parsed as part of it, producing a query syntax error and an empty output file. Since himalaya exits 0 on this parse error, the retries were futile; the fix is to move flags before the query (e.g. `himalaya envelope list --account default --output json after 2026-08-29`) and to validate by checking stderr or JSON content rather than exit code.

## Facts
- Command: `himalaya envelope list --account default after 2026-08-29 --output json` run from /tmp in a 3-iteration retry loop.
- Error from himalaya: `cannot parse search emails query 'after 2026-08-29 --output json'` with parse failure at column 18 pointing at the `-` of `--output` — "found - expected `and`, `or`, or end of input".
- The `--output json` flag must appear BEFORE the date query; anything after `after 2026-08-29` is treated as part of the search query string.
- All 3 attempts returned exit=0 with 0 bytes written to /tmp/inbox_after.json, so the retry loop's non-empty check never succeeded.
- Exit code 0 is misleading: the CLI reports parse errors on stderr (/tmp/him_err.txt) while still exiting 0, so exit-status checks alone cannot detect failure.
- Final `head -c 2000 /tmp/inbox_after.json` produced no output.

## Concepts
- himalaya CLI
- CLI flag ordering
- email envelope listing
- search query parsing
- exit code masking errors
- retry loop
- 邮件命令行检索

## Files
- `/tmp/inbox_after.json`

_Importance: 4 · Confidence: 1_
