---
type: CommandRun
title: himalaya email search query parse error
description: Terminal command failed to parse date-based envelope search query
resource: agentmemory://observation/obs_mxzec2fn_ee5c362d24c7
tags: ["himalaya CLI", "email envelope search", "command-line argument parsing", "terminal command execution", "commandrun"]
timestamp: 2026-12-23T00:30:21.011065+00:00
source: agentmemory
session_id: local-22dc93bb94ff175e7d49403539301a37398cdd858beb856ae5b127662cc44316
importance: 4
confidence: 1
---
# Summary

A himalaya CLI command to search email envelopes by date failed because the `--page-size` flag was not accepted as part of the query syntax. The parser required spaces or logical operators between filters and received `--page-size` directly after the date value. Although the tool reported an error, the terminal command exited with code 0 after 756 ms.

## Facts
- Invoked /opt/homebrew/bin/himalaya envelope search --account default date 2026-12-22 --page-size 100 via terminal
- himalaya returned parse error: cannot parse search emails query `date 2026-12-22 --page-size 100`
- Parser expected space between filters, `and`, `or`, or end of input at query position 1:17 before `--page-size`
- Command duration 756 ms; shell exit code 0 despite himalaya error; no error_message or exception recorded

## Concepts
- himalaya CLI
- email envelope search
- command-line argument parsing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
