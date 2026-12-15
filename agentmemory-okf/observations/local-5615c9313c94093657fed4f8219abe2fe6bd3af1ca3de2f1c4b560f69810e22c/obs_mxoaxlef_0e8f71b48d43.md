---
type: FileRead
title: Read Himalaya envelope search help
description: Inspecting documentation for envelope search syntax
resource: agentmemory://observation/obs_mxoaxlef_0e8f71b48d43
tags: ["CLI search syntax", "email envelope search", "himalaya CLI", "fileread"]
timestamp: 2026-12-15T06:09:38.967824+00:00
source: agentmemory
session_id: local-5615c9313c94093657fed4f8219abe2fe6bd3af1ca3de2f1c4b560f69810e22c
importance: 2
confidence: 1
---
# Summary

The user read the help documentation for the `himalaya envelope search` command from a triage file. This provides the necessary syntax for filtering and sorting email envelopes using the Himalaya CLI.

## Facts
- Command: `himalaya envelope search [OPTIONS] [QUERY]...`
- Supports filter conditions: `date`, `after`, `from`, `to`, `subject`, `body`, and `flag` (seen|answered|flagged|draft)
- Supports boolean logic: `and`, `or`, `not` with parentheses
- Supports sorting: `order by <date|from|to|subject> [asc|desc]`
- Options include `--mailbox`, `--page`, `--page-size`, `--config`, `--account`, and `--backend`
- Backends supported: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp

## Concepts
- CLI search syntax
- email envelope search
- himalaya CLI

## Files
- `/tmp/triage-searchhelp.txt`

_Importance: 2 · Confidence: 1_
