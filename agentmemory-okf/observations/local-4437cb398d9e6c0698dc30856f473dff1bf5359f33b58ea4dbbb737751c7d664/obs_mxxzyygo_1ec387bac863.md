---
type: CommandRun
title: Himalaya email search query failed due to flag parsing error
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_mxxzyygo_1ec387bac863
tags: ["Himalaya email CLI", "command-line flag parsing", "email search query syntax", "commandrun"]
timestamp: 2026-12-22T01:00:28.536516+00:00
source: agentmemory
session_id: local-4437cb398d9e6c0698dc30856f473dff1bf5359f33b58ea4dbbb737751c7d664
importance: 3
confidence: 1
---
# Summary

A himalaya CLI command to search Gmail emails by date failed because --page-size 60 was interpreted as part of the search query rather than a CLI flag. The shell quoting left the flag unseparated from the query string, causing himalaya's query parser to reject the unexpected hyphen. The command reported exit code 0 despite the error output.

## Facts
- Tool: terminal; command: /opt/homebrew/bin/himalaya envelope search --account gmail "date 2026-12-20" --page-size 60 2>&1 | head -70
- Error: cannot parse search emails query `date 2026-12-20 --page-size 60` — found '-' expected space between filters, `and`, `or`, or end of input
- Exit code: 0, status: ok, is_error: false despite error message in command output
- Task ID: cron:4146a8cc1cca:7576fafaf7e54c3da18c915e3aec4818

## Concepts
- Himalaya email CLI
- command-line flag parsing
- email search query syntax

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
