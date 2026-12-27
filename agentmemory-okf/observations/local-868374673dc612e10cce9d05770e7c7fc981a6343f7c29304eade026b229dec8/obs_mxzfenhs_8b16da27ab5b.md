---
type: CommandRun
title: himalaya Gmail search query parse error
description: Terminal command failed to parse email search query with --page-size flag
resource: agentmemory://observation/obs_mxzfenhs_8b16da27ab5b
tags: ["himalaya email CLI", "Gmail search query syntax", "command-line argument parsing", "shell pipeline exit codes", "commandrun"]
timestamp: 2026-12-23T01:00:21.232041+00:00
source: agentmemory
session_id: local-868374673dc612e10cce9d05770e7c7fc981a6343f7c29304eade026b229dec8
importance: 4
confidence: 1
---
# Summary

A himalaya CLI command to search Gmail emails by date failed because the query parser treated --page-size as part of the search query rather than a separate flag. The parser expects spaces between filters or logical operators (and/or), not bare dashes. Despite the error, the shell returned exit code 0 due to the tail pipeline.

## Facts
- Command: cd ~ && /opt/homebrew/bin/himalaya envelope search --account gmail "date 2026-12-22" --page-size 60 2>&1 | tail -60
- Error: cannot parse search emails query `date 2026-12-22 --page-size 60` - found '-' expected space between filters, `and`, `or`, or end of input
- The --page-size flag was absorbed into the query string instead of being parsed as a separate argument
- Shell pipeline exit code was 0 despite himalaya error because output was piped through tail
- Command duration: 658ms; task ID: cron:4146a8cc1cca:190f83664cf2476ba4bb3aeccdbe5a80

## Concepts
- himalaya email CLI
- Gmail search query syntax
- command-line argument parsing
- shell pipeline exit codes

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
