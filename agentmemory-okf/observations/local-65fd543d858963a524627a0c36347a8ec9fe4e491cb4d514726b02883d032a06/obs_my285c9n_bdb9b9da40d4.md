---
type: CommandRun
title: Himalaya email search failed due to flag parsing
description: Terminal command searched unread emails via himalaya for default and gmail accounts
resource: agentmemory://observation/obs_my285c9n_bdb9b9da40d4
tags: ["himalaya", "email CLI", "IMAP search query parsing", "command-line flags", "commandrun"]
timestamp: 2026-12-25T00:00:27.995989+00:00
source: agentmemory
session_id: local-65fd543d858963a524627a0c36347a8ec9fe4e491cb4d514726b02883d032a06
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to search unread emails using himalaya for both default and gmail accounts, but failed because the --page-size flag was not separated from the search query, causing himalaya to parse `--page-size 15` as part of the IMAP search query. The error diagnostic pointed at the '-' character in --page-size. Both accounts produced identical parse errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default 'not flag seen' --page-size 15 and same for gmail account
- Error: cannot parse search emails query `not flag seen --page-size 15`; found '-' expected space between filters, `and`, `or`, or end of input
- --page-size 15 was parsed as part of the IMAP search query rather than as a CLI flag
- Identical failure occurred for both 'default' and 'gmail' accounts
- exit_code was 0 despite the error output

## Concepts
- himalaya
- email CLI
- IMAP search query parsing
- command-line flags

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
