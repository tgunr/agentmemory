---
type: CommandRun
title: Himalaya email search command fails to parse query
description: Terminal command using himalaya envelope search with date filter and page-size flag
resource: agentmemory://observation/obs_mxy4944a_ad9c99e697ad
tags: ["himalaya", "email CLI", "command-line argument parsing", "commandrun"]
timestamp: 2026-12-22T03:00:20.890247+00:00
source: agentmemory
session_id: local-e911e505570835a5788f0e2505c08176e244c8d75080271f48a9fd51287bbd47
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to search emails via the himalaya CLI for date 2026-12-21 with a page size of 60. The command failed because himalaya's query parser rejected `--page-size` as part of the query string, expecting `and`, `or`, or end of input instead of a hyphenated flag. The shell exit code was 0, but the tool output captured himalaya's error message, indicating the flag placement or query syntax needs correction.

## Facts
- Command: cd ~; /opt/homebrew/bin/himalaya envelope search --account default date 2026-12-21 --page-size 60 2&>1 | head -60
- Error: cannot parse search emails query `date 2026-12-21 --page-size 60`
- Himalaya parser error: found '-' expected space between filters, `and`, `or`, or end of input at query position 1:17
- Shell exit code was 0 despite himalaya returning an error message in tool output
- Tool duration: 5256 ms, status: ok, is_error: false

## Concepts
- himalaya
- email CLI
- command-line argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
