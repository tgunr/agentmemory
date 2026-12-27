---
type: CommandRun
title: himalaya email search query parse error
description: --page-size flag placed inside quoted query string
resource: agentmemory://observation/obs_mxvoe3vn_4c1795e0b99e
tags: ["himalaya email CLI", "command-line argument parsing", "shell quoting", "commandrun"]
timestamp: 2026-12-20T10:00:47.647239+00:00
source: agentmemory
session_id: local-122d39125814ea73d7852678eafd6a1fc9053034919f2f3febf56106536660b2
importance: 3
confidence: 1
---
# Summary

The user attempted to search emails with subject "Sanoid" using the himalaya CLI, but placed --page-size inside the quoted query argument. The himalaya query parser interpreted --page-size as part of the search filter syntax instead of a separate flag, causing a parse error. The flag must be moved outside the quoted query string.

## Facts
- Command run: /opt/homebrew/bin/himalaya envelope search --account default 'subject "Sanoid"' --page-size 15
- Error: cannot parse search emails query `subject "Sanoid" --page-size 15`
- Query parser found `--` where it expected space between filters, `and`, `or`, or end of input
- `--page-size` was inside single quotes with the subject filter, so it was treated as part of the search query rather than a CLI flag
- Command exit code was 0 despite the parse error being printed

## Concepts
- himalaya email CLI
- command-line argument parsing
- shell quoting

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
