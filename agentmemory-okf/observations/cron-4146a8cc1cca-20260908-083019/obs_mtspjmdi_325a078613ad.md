---
type: CommandRun
title: himalaya envelope list fails: unknown --account flag
description: Attempt to list inbox envelopes for a date range using himalaya CLI
resource: agentmemory://observation/obs_mtspjmdi_325a078613ad
tags: ["himalaya CLI", "email envelope listing", "CLI flag validation", "command-line error", "commandrun"]
timestamp: 2026-09-08T13:30:56.594518+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_083019
importance: 2
confidence: 1
---
# Summary

A terminal attempt to list email envelopes for 2026-09-08 with himalaya failed because the Top-level --account flag is not supported in this version of the CLI. The command must be corrected by checking himalaya --help or placing the account selection in config/appropriate subcommand options.

## Facts
- Command: himalaya --account default envelope list --inbox --date 2026-09-08 --limit 100
- Error: unexpected argument '--account' found
- himalaya CLI usage: himalaya [OPTIONS] [COMMAND]
- Exit code reported as 0 despite the error output
- Working directory: /Users/davec
- Attempted to filter envelopes by --inbox, --date 2026-09-08, and --limit 100

## Concepts
- himalaya CLI
- email envelope listing
- CLI flag validation
- command-line error

_Importance: 2 · Confidence: 1_
