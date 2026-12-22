---
type: CommandRun
title: himalaya email search query parse failure
description: Searched subject filters across default and gmail accounts
resource: agentmemory://observation/obs_mxw18x4a_0d875ee9b02d
tags: ["himalaya email client", "IMAP search query syntax", "command-line flag parsing", "commandrun"]
timestamp: 2026-12-20T16:00:40.618688+00:00
source: agentmemory
session_id: local-abf52527285f4224d61739664dba56a0e4615273a4cb009e14f8f3db2cffa32d
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to search emails with urgent/deadline-related subjects across two himalaya email accounts, but himalaya's query parser rejected the --page-size flag when it followed OR-separated filter terms. The same parse error occurred for both the default and gmail accounts, preventing any results from being returned despite the exit code being 0.

## Facts
- Terminal command ran himalaya envelope search for accounts default and gmail
- Query used OR-separated subject filters: deadline, urgent, "final notice", "action required", expiring
- himalaya rejected --page-size 15 when appended after OR-separated filter terms
- Error message: found '-' expected space between filters, `and`, `or`, or end of input
- Both accounts produced identical parse errors; no email results returned
- Command exit code was 0 despite the error output
- Command duration was 1443ms

## Concepts
- himalaya email client
- IMAP search query syntax
- command-line flag parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
