---
type: CommandRun
title: himalaya email search query parse error
description: Failed to parse after 2026-12-18 --page-size 60 query syntax
resource: agentmemory://observation/obs_mxvqiq8a_5ee0f699e4a7
tags: ["himalaya CLI", "email search query syntax", "command-line flag parsing", "commandrun"]
timestamp: 2026-12-20T11:00:22.472610+00:00
source: agentmemory
session_id: local-775f53d10e81d350397dd8eca902d6a5e612045a11e7d5d8235578b1faca3020
importance: 4
confidence: 1
---
# Summary

The user attempted to search emails in himalaya using a date filter combined with a page size flag, but the query parser rejected `--page-size` as invalid syntax within the filter expression. This indicates himalaya's `envelope search` subcommand does not separate positional query arguments from flags in the expected position, requiring query syntax adjustment or flag reordering.

## Facts
- Command executed: cd ~; /opt/homebrew/bin/himalaya envelope search --account default after 2026-12-18 --page-size 60 2&>1 | tail -60
- Error returned: cannot parse search emails query `after 2026-12-18 --page-size 60`
- Parser failure at position 1:18: found '-' expected space between filters, `and`, `or`, or end of input
- The --page-size flag was consumed as part of the query string instead of being recognized as a separate CLI flag
- Process exit code was 0 despite the error message being printed

## Concepts
- himalaya CLI
- email search query syntax
- command-line flag parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
