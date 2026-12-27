---
type: CommandRun
title: himalaya envelope search query parse error
description: terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_mxy5briy_245f3a425151
tags: ["CLI argument parsing", "himalaya email client", "shell quoting", "commandrun"]
timestamp: 2026-12-22T03:30:24.154435+00:00
source: agentmemory
session_id: local-07f881b7ba3a2e2d4025b630714903819242b9c5b338c19bd76a0745e8b35ff8
importance: 4
confidence: 1
---
# Summary

A terminal command invoking himalaya's envelope search failed because `--page-size 40` appeared within the quoted search query string `'not flag seen' --page-size 40`. The himalaya CLI treated `--page-size` as search query syntax and emitted a parse error at the hyphen. The pagination flag must be positioned outside the quoted query argument.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default 'not flag seen' --page-size 40 2>&1 | tail -45
- Tool: terminal, tool_call_id call_31cc762619ae0b0a68d2c322, duration 1000 ms
- himalaya error: cannot parse search emails query `not flag seen --page-size 40`; found '-' expected space between filters, `and`, `or`, or end of input at query:1:15
- Cause: `--page-size 40` was placed inside the single-quoted search query argument instead of as a separate CLI flag outside the quotes

## Concepts
- CLI argument parsing
- himalaya email client
- shell quoting

_Importance: 4 · Confidence: 1_
