---
type: CommandRun
title: Himalaya email search query parsing failed
description: Terminal command searched default and gmail accounts but query rejected
resource: agentmemory://observation/obs_mxzb5r49_d03e9be567c5
tags: ["himalaya email CLI", "email search query parsing", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T23:01:27.561777+00:00
source: agentmemory
session_id: local-8c83971223fc4e7c2d451302629c5dbbdf93ada9b30958f6a752574af7782578
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to search emails using the himalaya CLI across two accounts with a compound subject-filter query dated after 2026-08-28, but himalaya's query parser rejected the syntax near the end of the expression. Both the default and gmail account searches failed with identical parsing errors, though the shell exit code remained 0 and the tool wrapper reported no error.

## Facts
- Terminal command ran at 2026-12-22T23:01:27.561777+00:00 with duration 1315ms
- Command used /opt/homebrew/bin/himalaya envelope search against accounts "default" and "gmail"
- Search query: after 2026-08-28 and subject filters (deadline, due, urgent, action required, invoice, expir, payment, renew)
- Himalaya rejected query: expected space between filters, `and`, `or`, or nested filter closing `)` near "renew"
- Both account searches produced identical parse errors
- Terminal exit_code was 0 and tool reported status ok despite command errors

## Concepts
- himalaya email CLI
- email search query parsing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
