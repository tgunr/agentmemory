---
type: CommandRun
title: Himalaya envelope list date argument failed
description: Attempted to list mail envelopes for two accounts and two dates via CLI.
resource: agentmemory://observation/obs_my16mprq_e8ffd63bd561
tags: ["Himalaya CLI", "email envelope listing", "shell loop", "CLI argument parsing", "date filtering", "commandrun"]
timestamp: 2026-12-24T06:30:13.238649+00:00
source: agentmemory
session_id: local-1dcefbcdf10f8fe9f6bbe21962d154d96fa9166c6c5a3d31982533318e100146
importance: 3
confidence: 1
---
# Summary

A shell loop attempted to query mail for the default and gmail accounts on 2026-12-23 and 2026-12-24 using himalaya envelope list with a date argument. Every invocation failed argument parsing because this himalaya usage does not accept the date argument as written. The terminal still exited with code 0, so a different date-filtering approach may be needed.

## Facts
- Ran a shell loop over accounts default and gmail and dates 2026-12-23 and 2026-12-24.
- Command used /opt/homebrew/bin/himalaya envelope list --account $a date $d.
- All four invocations returned error: unexpected argument 'date' found and usage for himalaya envelope list [OPTIONS].
- The terminal reported exit_code 0 and status ok even though the himalaya output contained argument-parsing errors.

## Concepts
- Himalaya CLI
- email envelope listing
- shell loop
- CLI argument parsing
- date filtering

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
