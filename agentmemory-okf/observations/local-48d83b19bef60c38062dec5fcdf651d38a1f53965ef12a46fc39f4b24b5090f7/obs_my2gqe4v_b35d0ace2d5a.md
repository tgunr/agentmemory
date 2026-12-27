---
type: CommandRun
title: Himalaya email search query syntax error
description: Terminal command failed parsing subject filter with -s flag
resource: agentmemory://observation/obs_my2gqe4v_b35d0ace2d5a
tags: ["Himalaya email CLI", "Command-line query parsing", "Email search syntax", "commandrun"]
timestamp: 2026-12-25T04:00:47.119534+00:00
source: agentmemory
session_id: local-48d83b19bef60c38062dec5fcdf651d38a1f53965ef12a46fc39f4b24b5090f7
importance: 3
confidence: 1
---
# Summary

A terminal command using Himalaya's envelope search failed because the `-s 10` flag was placed immediately after the subject query without proper separation. Himalaya's query parser requires filters to be separated by spaces, `and`, `or`, or end of input, so the `-s` token triggered a parse error. The shell pipeline still returned exit code 0 because the error was written to stderr and stdout was consumed by head.

## Facts
- Himalaya envelope search command at /opt/homebrew/bin/himalaya failed with query parser error
- Error: found '-' expected space between filters, `and`, `or`, or end of input
- Command searched account default for subject \"Sanoid/Syncoid\" with -s 10 flag appended directly after query
- Himalaya binary located at /opt/homebrew/bin/himalaya (macOS Homebrew path)
- Terminal tool reported exit_code 0, is_error false, status ok despite himalaya stderr error (piped through head)
- Command duration was 1118ms

## Concepts
- Himalaya email CLI
- Command-line query parsing
- Email search syntax

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
