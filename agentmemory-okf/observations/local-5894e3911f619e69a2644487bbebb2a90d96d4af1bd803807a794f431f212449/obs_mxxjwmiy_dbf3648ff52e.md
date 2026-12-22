---
type: CommandRun
title: Himalaya junk mail search failed on Gmail and iCloud
description: IMAP SELECT errors: junk mailbox missing on both accounts
resource: agentmemory://observation/obs_mxxjwmiy_dbf3648ff52e
tags: ["email search", "IMAP", "himalaya CLI", "junk folder", "mailbox selection", "commandrun"]
timestamp: 2026-12-21T17:30:45.898785+00:00
source: agentmemory
session_id: local-5894e3911f619e69a2644487bbebb2a90d96d4af1bd803807a794f431f212449
importance: 3
confidence: 1
---
# Summary

A terminal command ran the himalaya CLI to list recent junk emails on Gmail and iCloud accounts. Both IMAP SELECT operations failed because the "junk" mailbox does not exist on either server, indicating folder name mismatches or account misconfiguration rather than a command error.

## Facts
- Command used /opt/homebrew/bin/himalaya to search junk mail after 2026-12-20, sorted by date desc, limit 25
- Gmail account error: IMAP SELECT failed: NO Unknown Mailbox: junk (Failure)
- Default/iCloud account error: IMAP SELECT failed: NO Mailbox does not exist
- Both searches used flags --account, -m junk, -s 25 with query "after 2026-12-20 order by date desc"
- Exit code 0, duration 1065ms, task ID cron:4146a8cc1cca:8e4e92841afc4085a15f9d0b48f884bd

## Concepts
- email search
- IMAP
- himalaya CLI
- junk folder
- mailbox selection

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
