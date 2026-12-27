---
type: CommandRun
title: himalaya envelope list failed with unexpected date argument
description: Terminal command to list email envelopes by date returned usage error
resource: agentmemory://observation/obs_my2ekjyz_9dc525b610ca
tags: ["himalaya CLI", "email envelope list", "CLI argument validation error", "commandrun"]
timestamp: 2026-12-25T03:00:15.515805+00:00
source: agentmemory
session_id: local-0113c5ea1fdfa3c6e4801e0bd21b9c9a75549fb8c154830127ea667b525a0429
importance: 3
confidence: 1
---
# Summary

A terminal command was run to list email envelopes via the himalaya CLI for the default account with a page size of 60, attempting to filter by date 2026-12-24. The command failed because himalaya's envelope list subcommand does not accept a positional date argument, producing a usage error instead of results. This indicates an incorrect CLI invocation pattern for date-filtered envelope listing.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account default --page-size 60 date 2026-12-24 2>&1 | tail -60
- himalaya returned: error: unexpected argument 'date' found
- himalaya envelope list does not accept a positional date argument
- Shell pipeline exit code was 0 despite himalaya usage error
- Command duration was 282ms

## Concepts
- himalaya CLI
- email envelope list
- CLI argument validation error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
