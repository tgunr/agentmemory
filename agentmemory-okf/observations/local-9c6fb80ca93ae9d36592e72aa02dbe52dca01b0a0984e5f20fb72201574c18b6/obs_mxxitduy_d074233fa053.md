---
type: CommandRun
title: Himalaya envelope list fails with unexpected 'date' argument
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_mxxitduy_d074233fa053
tags: ["Himalaya CLI", "command-line argument error", "email envelope listing", "commandrun"]
timestamp: 2026-12-21T17:00:15.082805+00:00
source: agentmemory
session_id: local-9c6fb80ca93ae9d36592e72aa02dbe52dca01b0a0984e5f20fb72201574c18b6
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to query email envelopes via the himalaya CLI for two dates, but the CLI rejected 'date' as an unsupported argument for the envelope list subcommand. Both date invocations failed with identical usage errors, indicating the command syntax must be corrected to use valid himalaya options.

## Facts
- Command attempted to list envelopes for dates 2026-12-20 and 2026-12-21 using /opt/homebrew/bin/himalaya envelope list --account default date $d
- Himalaya CLI returned "error: unexpected argument 'date' found" for both dates
- Correct usage per CLI: himalaya envelope list [OPTIONS]
- Shell exit code was 0 despite himalaya producing errors
- Command duration was 288ms, task ID cron:4146a8cc1cca:47ae7d6da02f4e04bbdc27afde41d2db

## Concepts
- Himalaya CLI
- command-line argument error
- email envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
