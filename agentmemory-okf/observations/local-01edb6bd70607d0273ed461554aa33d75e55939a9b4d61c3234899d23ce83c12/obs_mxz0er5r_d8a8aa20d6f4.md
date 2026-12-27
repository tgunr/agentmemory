---
type: CommandRun
title: himalaya envelope search query parse failure
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_mxz0er5r_d8a8aa20d6f4
tags: ["himalaya CLI", "email search query parsing", "command-line argument parsing", "Gmail API", "commandrun"]
timestamp: 2026-12-22T18:00:31.743831+00:00
source: agentmemory
session_id: local-01edb6bd70607d0273ed461554aa33d75e55939a9b4d61c3234899d23ce83c12
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to search Gmail emails using himalaya envelope search for date 2026-12-22 with page-size 100. The command failed because himalaya's query parser could not handle `--page-size` as part of the search query, expecting spaces between filters or `and`/`or` keywords instead. Despite the command error, the tool call itself returned success status with exit code 0.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account gmail date 2026-12-22 --page-size 100 2>& | head -60
- Error: cannot parse search emails query `date 2026-12-22 --page-size 100`
- Parse error at query:1:17 — found '-' expected space between filters, `and`, `or`, or end of input
- Command exit code: 0; tool call status: ok, is_error: false
- Duration: 692 ms
- Task ID: cron:4146a8cc1cca:e17f2425ab9546d79b7d7db01633a540

## Concepts
- himalaya CLI
- email search query parsing
- command-line argument parsing
- Gmail API

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
