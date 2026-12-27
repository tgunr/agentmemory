---
type: CommandRun
title: Himalaya email search query rejected due to parse error
description: Terminal command executed via post_tool_call hook
resource: agentmemory://observation/obs_mxy24gjd_cc2d23ec8ca7
tags: ["himalaya email CLI", "email search query syntax", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T02:00:44.473708+00:00
source: agentmemory
session_id: local-dd4b17c1edeb2a7c38c7daf44d07e704959de709cfae9e8a1732823bec1d7c21
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to search emails using himalaya's envelope search with a date-based query. The query `after 2026-12-21 19:00` was rejected by himalaya's parser because it requires spaces between filters or logical operators like `and`/`or`. The wrapper returned exit code 0 despite the underlying himalaya failure.

## Facts
- Command: cd ~ && /opt/homebrew/bin/himalaya envelope search --account default -- "after 2026-12-21 19:00" 2&>1 | cut -c1-190 | head -40
- Tool: terminal, duration: 857ms, exit_code: 0, is_error: false
- Himalaya error: cannot parse search emails query `after 2026-12-21 19:00`
- Parse error location: query:1:18, found '1' expected space between filters, `and`, `or`, or end of input
- Suggestion from himalaya: run with --log-level to enable more verbose logs

## Concepts
- himalaya email CLI
- email search query syntax
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
