---
type: CommandRun
title: Himalaya date filter returns empty while before filter returns same-day emails
description: Tested himalaya envelope list with before vs date filters on 2026-08-30
resource: agentmemory://observation/obs_mtf71bcy_2bc3b561e2f0
tags: ["himalaya CLI", "IMAP envelope list date filter", "email date filtering bug", "commandrun"]
timestamp: 2026-08-30T02:31:49.181468+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_213011
importance: 5
confidence: 1
---
# Summary

The user ran a sanity check comparing himalaya's `before 2026-08-30` and `date 2026-08-30` envelope filters. The `before` filter returned email history including messages from 2026-08-30 01:15 UTC, but the `date` filter returned an empty array despite those same-day messages existing. This suggests the `date` subcommand may not match messages received on that date, or there is an IMAP SEARCH date-format mismatch.

## Facts
- Command ran at 2026-08-30T02:31:49.181468+00:00 in /tmp using himalaya CLI
- `himalaya envelope list --account default --output json before 2026-08-30` exited 0, returned 2692 bytes including emails dated "2026-08-30 01:15+00:00"
- `himalaya envelope list --account default --output json date 2026-08-30` exited 0 but returned only `[]` (2 bytes)
- stderr for date filter showed WARN: missing required UNSEEN OK untagged response and rectified missing text
- Output files: /tmp/sanity.json, /tmp/sanity_err.txt, /tmp/today.json, /tmp/today_err.txt

## Concepts
- himalaya CLI
- IMAP envelope list date filter
- email date filtering bug

## Files
- `/tmp/sanity.json`
- `/tmp/sanity_err.txt`
- `/tmp/today.json`
- `/tmp/today_err.txt`

_Importance: 5 · Confidence: 1_
