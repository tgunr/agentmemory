---
type: Error
title: himalaya envelope list rejected --all flag as invalid query
description: Probing the himalaya CLI for an email listing command; the --all option is not a valid search query
resource: agentmemory://observation/obs_mtokkk6q_fda744c0de13
tags: ["himalaya CLI", "email envelope listing", "search query parser", "CLI flag validation", "pipeline exit code masking", "error"]
timestamp: 2026-09-05T16:00:37.671972+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_110013
importance: 3
confidence: 1
---
# Summary

An attempt to enumerate all email envelopes using himalaya failed because `--all` is parsed as a search query token, not a recognized flag. To list mail the command must either omit the query entirely or use valid query terms (not, date, before, after, from, to, subject, body, flag) or a nested filter. Note the pipeline's exit code 0 hides the real error, so error detection should avoid piping through head or use PIPESTATUS.

## Facts
- Command run: `himalaya envelope list --account default --all 2>&1 | head -20 || echo "HIMALAYA_FAIL"` with a 15s timeout
- CLI output: "Error: cannot parse search emails query `--all`"
- Parser expected one of: `not`, `date`, `before`, `after`, `from`, `to`, `subject`, `body`, `flag`, or a nested filter
- Exit code reported as 0 because the pipe to `head` masked the failure; the HIMALAYA_FAIL fallback never triggered
- himalaya treats positional arguments to `envelope list` as a search query rather than flags

## Concepts
- himalaya CLI
- email envelope listing
- search query parser
- CLI flag validation
- pipeline exit code masking

_Importance: 3 · Confidence: 1_
