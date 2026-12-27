---
type: CommandRun
title: Himalaya email search fails due to malformed query syntax
description: Terminal command searched emails for 2026-12-23 and 2026-12-24 across default and gmail accounts
resource: agentmemory://observation/obs_my2iv4zf_c98f4ff89c0f
tags: ["himalaya CLI", "email search query parsing", "command-line argument separation", "commandrun"]
timestamp: 2026-12-25T05:00:27.771420+00:00
source: agentmemory
session_id: local-a2ae5f751bc4ee88087710c1714159de20c97e9148cbce0e8b779582571829a4
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to search emails via the himalaya CLI for two dates across two accounts, but failed because the `-s 60` size limit flag was appended directly to the date query without proper separation. Himalaya's query parser rejected the input, expecting a space or logical operator before the hyphen. All four searches returned identical parse errors, indicating the command syntax needs correction to separate the date filter from the size flag.

## Facts
- Command used /opt/homebrew/bin/himalaya envelope search with date queries and -s 60 size flag
- Searched accounts "default" and "gmail" for dates 2026-12-23 and 2026-12-24
- All four searches failed with identical error: cannot parse search emails query due to '-' after date
- Himalaya query parser expects space between filters, `and`, `or`, or end of input before `-s`
- Tool wrapper reported is_error=false and exit_code=0 despite command output containing errors

## Concepts
- himalaya CLI
- email search query parsing
- command-line argument separation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
