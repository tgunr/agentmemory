---
type: CommandRun
title: Himalaya Gmail envelope list via terminal
description: post_tool_call hook output from terminal tool
resource: agentmemory://observation/obs_mxw3diih_d204fa1c3744
tags: ["himalaya CLI", "Gmail", "email envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-20T17:00:14.201347+00:00
source: agentmemory
session_id: local-b3e4e4da989cee1ecd0caaf327686ba417b9f4d8f3a374d6b52058107bbc0214
importance: 4
confidence: 1
---
# Summary

A terminal command ran the himalaya CLI to list Gmail envelopes (message headers) with page size 25, returning successfully in about one second. The result is an ASCII-formatted table showing the 25 most recent emails, including subjects, senders, dates, and sizes, useful for inbox inspection or automation context.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25 2>&1 | tail -40, timeout: 120s
- Duration: 1013 ms, status: ok, is_error: false, error_message: null
- Task ID: cron:4146a8cc1cca:e66f5bfed1994371a1f74c694a36f144, tool_call_id: call_a5c9191edf25bfb85d536e4d
- Output: ASCII table of Gmail messages with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Message IDs range from 114795 to 114807; all rows flagged with asterisk
- Sample senders: Trending on Nextdoor, davec@mac.com, History, Quora Suggested Spaces, Quora Digest, Microsoft Rewards, VoIP.ms
- Output was truncated after message ID 114795

## Concepts
- himalaya CLI
- Gmail
- email envelope listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
