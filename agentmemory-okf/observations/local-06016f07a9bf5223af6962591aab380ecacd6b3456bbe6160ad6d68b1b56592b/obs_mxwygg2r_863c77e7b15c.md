---
type: CommandRun
title: himalaya envelope search fails because --page-size placed inside query string
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_mxwygg2r_863c77e7b15c
tags: ["himalaya email CLI", "CLI query parsing", "command-line flag placement", "commandrun"]
timestamp: 2026-12-21T07:30:19.107201+00:00
source: agentmemory
session_id: local-06016f07a9bf5223af6962591aab380ecacd6b3456bbe6160ad6d68b1b56592b
importance: 4
confidence: 1
---
# Summary

A terminal command searched emails using the himalaya CLI on the default account for messages after 2026-12-19, but `--page-size 60` was appended inside the quoted query argument instead of passed as a separate CLI flag. The himalaya query parser rejected the hyphen character and returned a parse error, although the process exit code remained 0.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default "after 2026-12-19" --page-size 60 2&>1 | tail -70
- Error: cannot parse search emails query `after 2026-12-19 --page-size 60`
- himalaya parser found `-` after the date, expected space between filters, `and`, `or`, or end of input
- Shell exit code was 0 despite the parse error appearing in command output
- Task ID: cron:4146a8cc1cca:dd7b046ab5d846f7b36d9d36a2879f33

## Concepts
- himalaya email CLI
- CLI query parsing
- command-line flag placement

_Importance: 4 · Confidence: 1_
