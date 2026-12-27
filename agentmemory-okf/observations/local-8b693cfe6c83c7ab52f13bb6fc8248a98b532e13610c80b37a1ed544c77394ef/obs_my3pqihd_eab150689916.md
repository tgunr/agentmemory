---
type: CommandRun
title: Searched Junk email folders via himalaya CLI
description: Ran himalaya envelope search for Junk mail dated 2026-12-25 on default and gmail accounts
resource: agentmemory://observation/obs_my3pqihd_eab150689916
tags: ["himalaya CLI email client", "junk folder search", "email header enumeration", "commandrun"]
timestamp: 2026-12-26T01:00:35.473529+00:00
source: agentmemory
session_id: local-8b693cfe6c83c7ab52f13bb6fc8248a98b532e13610c80b37a1ed544c77394ef
importance: 4
confidence: 1
---
# Summary

A terminal command searched Junk folders across two email accounts using the himalaya CLI client for messages dated 2026-12-25. The command completed successfully in ~2.1 seconds and returned a table of spam/junk email headers including subjects, senders, dates, and sizes, though output was truncated. This is a routine email search operation with no modifications made.

## Facts
- Command used /opt/homebrew/bin/himalaya envelope search with -m Junk -s 50 date 2026-12-25
- Searched both default and gmail accounts sequentially
- Command duration 2102ms, status ok, no error
- task_id: cron:4146a8cc1cca:cfb80f196347467ab3914b330d38c2a9
- Results table shows columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Sample junk senders include Paramount+, pharma hides, VEVOR Home Store, Fabletics, History Facts, The Flyover
- Output truncated after displaying ~15 rows of junk email headers

## Concepts
- himalaya CLI email client
- junk folder search
- email header enumeration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
