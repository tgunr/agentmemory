---
type: CommandRun
title: Himalaya email search query parse error
description: Terminal command using himalaya envelope search for Gmail
resource: agentmemory://observation/obs_mxwyggla_3b97ef52a757
tags: ["Himalaya email client CLI", "Command-line argument parsing", "Gmail search", "commandrun"]
timestamp: 2026-12-21T07:30:19.774285+00:00
source: agentmemory
session_id: local-06016f07a9bf5223af6962591aab380ecacd6b3456bbe6160ad6d68b1b56592b
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to search Gmail emails using Himalaya's envelope search with a date filter and page-size flag. The command failed because `--page-size 60` was included inside the quoted search query string rather than passed as a separate command-line argument, causing Himalaya's query parser to reject the `-` character. The error suggests using spaces, `and`, or `or` between filters instead.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope search --account gmail "after 2026-12-19" --page-size 60 2>&1 | tail -70
- Himalaya returned parse error: cannot parse search emails query `after 2026-12-19 --page-size 60`
- Error cause: --page-size 60 was placed inside the quoted query string instead of as a separate CLI flag
- Himalaya query parser expects space, `and`, `or`, or end of input between filters, not `-`
- Command exited with code 0 despite the parse error message
- Task ID: cron:4146a8cc1cca:dd7b046ab5d846f7b36d9d36a2879f33, duration: 575ms

## Concepts
- Himalaya email client CLI
- Command-line argument parsing
- Gmail search

_Importance: 5 · Confidence: 1_
