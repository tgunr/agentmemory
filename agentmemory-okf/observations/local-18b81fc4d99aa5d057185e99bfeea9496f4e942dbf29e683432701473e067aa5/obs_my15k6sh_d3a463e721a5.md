---
type: CommandRun
title: Himalaya envelope search query parse error
description: Cron mail check via himalaya for accounts default/gmail on 2026-12-23 and 2026-12-24 failed because --page-size was embedded in the query
resource: agentmemory://observation/obs_my15k6sh_d3a463e721a5
tags: ["himalaya CLI", "envelope search", "email query syntax", "CLI argument parsing", "mail automation", "commandrun"]
timestamp: 2026-12-24T06:00:15.713472+00:00
source: agentmemory
session_id: local-18b81fc4d99aa5d057185e99bfeea9496f4e942dbf29e683432701473e067aa5
importance: 2
confidence: 1
---
# Summary

A scheduled mail check tried to list envelopes for the default and gmail accounts on two dates using himalaya. The pagination flag was placed inside the search query, so himalaya's query parser rejected it with an "expected space between filters" error for all four account/date combinations. The loop exited 0 only because tail masked the errors, so the mail data was not retrieved.

## Facts
- Command looped over accounts default and gmail and dates 2026-12-23 and 2026-12-24, running `/opt/homebrew/bin/himalaya envelope search --account $a date $d --page-size 100` piped through `tail -40`.
- All four invocations failed with: cannot parse search emails query `date 2026-12-23 --page-size 100` (and the same for 2026-12-24).
- Error detail: at query position 17, `found '-' expected space between filters, and, or, or end of input` — the query parser treated `--page-size 100` as part of the email query rather than a CLI flag.
- Command reported exit_code 0 because the pipeline ended with `tail`, masking the failures.
- Fix requires passing pagination as a proper himalaya CLI option outside the query string or omitting it; `--page-size` is not valid inside the query.

## Concepts
- himalaya CLI
- envelope search
- email query syntax
- CLI argument parsing
- mail automation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
