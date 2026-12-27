---
type: CommandRun
title: Himalaya envelope search failed due to inline page-size flag
description: Terminal command attempted to search Gmail account via Himalaya; CLI rejected the query syntax.
resource: agentmemory://observation/obs_mxy5bs0f_b41b4825093b
tags: ["Himalaya CLI email search", "CLI query syntax", "command-line pagination options", "terminal tool error handling", "commandrun"]
timestamp: 2026-12-22T03:30:24.783448+00:00
source: agentmemory
session_id: local-07f881b7ba3a2e2d4025b630714903819242b9c5b338c19bd76a0745e8b35ff8
importance: 2
confidence: 1
---
# Summary

A terminal command used himalaya envelope search to look for emails in the gmail account matching 'not flag seen' and requested 40 results. The CLI did not accept --page-size inside the query string and reported a parse error expecting filters separated by spaces, and, or, or end of input. The tool wrapper still reported success metadata, so the failure is visible only in the command output.

## Facts
- Command run: /opt/homebrew/bin/himalaya envelope search --account gmail 'not flag seen --page-size 40' 2>&1 | tail -45, with timeout 120.
- Himalaya returned a parse error: cannot parse search emails query 'not flag seen --page-size 40'; at query position 1:15 it found '-' and expected a space between filters, 'and', 'or', or end of input.
- The command output suggested running with --log-level to enable more verbose logs.
- Tool metadata reported status ok, is_error false, error_message null, exit_code 0, and duration_ms 572 despite the parse error in command output.
- Task context: cron:4146a8cc1cca:970e2eb3c8124fb287f017a670040525.

## Concepts
- Himalaya CLI email search
- CLI query syntax
- command-line pagination options
- terminal tool error handling

_Importance: 2 · Confidence: 1_
