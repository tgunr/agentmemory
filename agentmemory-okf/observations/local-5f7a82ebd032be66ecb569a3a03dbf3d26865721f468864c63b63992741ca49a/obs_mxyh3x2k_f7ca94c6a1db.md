---
type: CommandRun
title: himalaya envelope search failed due to query syntax error
description: Terminal command searching INBOX emails since 2026-12-20 on default and gmail accounts
resource: agentmemory://observation/obs_mxyh3x2k_f7ca94c6a1db
tags: ["himalaya CLI", "email search query parsing", "command-line flag syntax", "commandrun"]
timestamp: 2026-12-22T09:00:13.484077+00:00
source: agentmemory
session_id: local-5f7a82ebd032be66ecb569a3a03dbf3d26865721f468864c63b63992741ca49a
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to search INBOX emails since 2026-12-20 across two himalaya accounts using the envelope search subcommand. The query failed because --folder and --page-size were embedded in the free-form query string rather than passed as proper CLI flags, causing himalaya's query parser to reject the input. The command exited with code 0 despite identical parse errors on both the default and gmail accounts.

## Facts
- Command ran at 2026-12-22T09:00:13.484077+00:00 via terminal tool (call_faa99e02b078827328b8a20f)
- Used /opt/homebrew/bin/himalaya envelope search for accounts "default" and "gmail"
- Attempted query: --folder INBOX --page-size 60 after 2026-12-20
- Both accounts returned identical error: cannot parse search emails query
- Parser error: found '-' expected `not`, `date`, `after`, `from`, `to`, `subject`, `body`, `flag`, or (nested filter)
- Exit code was 0 despite parse errors on both accounts
- --folder and --page-size were incorrectly passed as part of the free-form query string instead of CLI flags

## Concepts
- himalaya CLI
- email search query parsing
- command-line flag syntax

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
