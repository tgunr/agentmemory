---
type: CommandRun
title: himalaya envelope list failed: unexpected argument date filter
description: Terminal command to list recent emails errored on filter syntax
resource: agentmemory://observation/obs_my0erqk7_22bfbc24086d
tags: ["himalaya CLI", "email envelope listing", "CLI argument syntax", "commandrun"]
timestamp: 2026-12-23T17:30:18.295382+00:00
source: agentmemory
session_id: local-1238cd298c5571249024458d624e510d9b5f4233930b2e8396916e5093253da1
importance: 3
confidence: 1
---
# Summary

A scheduled cron task attempted to list emails received after 2026-12-21 using himalaya, but the date filter was passed as a positional argument which the CLI does not accept. The command needs the correct option flag for date filtering.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default "after 2026-12-21" --page-size 100
- Error: unexpected argument 'after 2026-12-21' found
- Exit code reported as 0 despite error output
- Filter syntax "after 2026-12-21" is not accepted as a positional argument

## Concepts
- himalaya CLI
- email envelope listing
- CLI argument syntax

_Importance: 3 · Confidence: 1_
