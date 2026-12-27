---
type: CommandRun
title: Himalaya email search query parsing error
description: --page-size placed inside quoted himalaya query string
resource: agentmemory://observation/obs_mxzghn6j_4095a24c7876
tags: ["CLI flag placement", "email search query parsing", "himalaya email client", "commandrun"]
timestamp: 2026-12-23T01:30:40.411206+00:00
source: agentmemory
session_id: local-f9ae494333824a338bbb90976d32c3cf61c714d740ba54ef37db070c989bef12
importance: 5
confidence: 1
---
# Summary

A terminal command ran himalaya envelope search to find unseen emails, but passed --page-size 20 inside the quoted query string instead of as a separate CLI argument. Himalaya's query parser rejected `flag unseen --page-size 20` because it expected end of input or logical operators after the filter. The terminal wrapper reported exit code 0 despite the himalaya parse failure.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default 'flag unseen --page-size 20' 2&>1 | head -30
- Himalaya returned parse error: cannot parse search emails query `flag unseen --page-size 20`
- Parser expected space between filters, `and`, `or`, or end of input after `flag unseen`
- Terminal exit_code was 0; himalaya error text appeared in tool_output.output
- duration_ms was 888; status ok, is_error false

## Concepts
- CLI flag placement
- email search query parsing
- himalaya email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
