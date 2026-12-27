---
type: CommandRun
title: hermes cron pause command rejected monitor argument
description: Terminal execution of hermes CLI failed with unrecognized argument error
resource: agentmemory://observation/obs_mumzmyz5_8217f6f3ff70
tags: ["CLI argument parsing", "hermes CLI", "cron job management", "commandrun"]
timestamp: 2026-09-29T18:06:34.379102+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

A user attempted to pause a cron job named "Important-mail monitor" using the hermes CLI, but the command failed because the CLI does not recognize monitor as a valid argument. The usage output shows hermes supports various global flags and subcommands, but the cron pause subcommand's argument syntax does not include a monitor parameter, suggesting the correct syntax may require a different argument structure or flag.

## Facts
- Command executed: hermes cron pause Important-mail monitor with 60s timeout
- Exit code: 2 (argument parsing error)
- Error message: hermes: error: unrecognized arguments: monitor
- The hermes CLI accepts global flags (--version, -z, --usage-file, -m, --provider, --reasoning, -t, --resume, etc.) but does not accept monitor as a positional argument for cron pause

## Concepts
- CLI argument parsing
- hermes CLI
- cron job management

## Files
- `hermes`

_Importance: 5 · Confidence: 1_
