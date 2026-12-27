---
type: CommandRun
title: himalaya envelope search query parse error
description: Cron task attempted to list emails dated 2026-12-22 via the Himalaya CLI
resource: agentmemory://observation/obs_mxzmwnm9_7a98e6009c05
tags: ["himalaya CLI", "email envelope search", "CLI query syntax", "shell piping", "cron automation", "commandrun"]
timestamp: 2026-12-23T04:30:18.513355+00:00
source: agentmemory
session_id: local-84feabe26f761f2572d6174ea321f96b60a6b2bed2db5e61e82b8f15bf31d5f5
importance: 2
confidence: 1
---
# Summary

A cron task tried to fetch email envelopes for 2026-12-22 using the Himalaya CLI. The search query failed to parse because --page-size was consumed into the query string and the date hyphen confused the filter parser, so no email list was returned. The command needs corrected flag placement or query quoting before it can work.

## Facts
- Ran command: /opt/homebrew/bin/himalaya envelope search --account default 'date 2026-12-22' --page-size 100 2>&1 | tail -60
- Himalaya error: cannot parse search emails query `date 2026-12-22 --page-size 100`
- Parser error: found '-' and expected a space between filters, `and`, `or`, or end of input
- Command exit code was 0 even though the output contained an error; stderr was merged with stdout via 2>&1 and piped to tail -60

## Concepts
- himalaya CLI
- email envelope search
- CLI query syntax
- shell piping
- cron automation

_Importance: 2 · Confidence: 1_
