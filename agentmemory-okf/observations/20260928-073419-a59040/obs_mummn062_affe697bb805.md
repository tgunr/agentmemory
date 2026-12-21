---
type: CommandRun
title: hermes cron runs CLI help output
description: Inspected usage/options for the cron runs subcommand
resource: agentmemory://observation/obs_mummn062_affe697bb805
tags: ["CLI help inspection", "hermes cron scheduler", "cron run history", "pagination limit", "commandrun"]
timestamp: 2026-09-29T12:02:40.917062+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 2
confidence: 1
---
# Summary

The agent queried the help text for the `hermes cron runs` subcommand to learn its interface. It supports an optional positional job_id filter and a --limit option capped at 500 rows, which matters for safely listing cron run history without unbounded output.

## Facts
- Usage: hermes cron runs [-h] [--limit LIMIT] [job_id]
- Positional argument: job_id — optional job ID filter
- Option: --limit LIMIT — rows to show, valid range 1-500
- Option: -h/--help prints help and exits
- Command exited with code 0 and no error

## Concepts
- CLI help inspection
- hermes cron scheduler
- cron run history
- pagination limit

_Importance: 2 · Confidence: 1_
