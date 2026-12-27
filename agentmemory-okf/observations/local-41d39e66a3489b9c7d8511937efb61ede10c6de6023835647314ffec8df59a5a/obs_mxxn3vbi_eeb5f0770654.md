---
type: CommandRun
title: Himalaya Gmail search fails due to malformed query flags
description: Terminal command attempted to search Gmail envelopes sorted by date
resource: agentmemory://observation/obs_mxxn3vbi_eeb5f0770654
tags: ["himalaya email CLI", "command line argument parsing", "shell quoting", "commandrun"]
timestamp: 2026-12-21T19:00:22.734229+00:00
source: agentmemory
session_id: local-41d39e66a3489b9c7d8511937efb61ede10c6de6023835647314ffec8df59a5a
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya to search Gmail envelopes ordered by date, but the -s 20 flag was absorbed into the query string, causing a parse error. The CLI suggested proper sorter syntax separated by spaces. Despite the error, the process exited with code 0.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail "order by date desc" -s 20 2>&1 | head -40
- Error: cannot parse search emails query `date desc -s 20` - found '-' expected space between sorters, `date`, `from`, `to`, or `subject`
- Exit code was 0 despite the parse error and error message output
- Tool call ID: call_820ee02fb9a34795b40bf376
- Task ID: cron:4146a8cc1cca:e6b220a6c719404f9d40b47540541f9c

## Concepts
- himalaya email CLI
- command line argument parsing
- shell quoting

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
