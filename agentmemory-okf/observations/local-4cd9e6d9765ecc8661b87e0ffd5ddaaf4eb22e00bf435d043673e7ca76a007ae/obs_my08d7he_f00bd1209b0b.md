---
type: CommandRun
title: himalaya envelope search failed on 'unseen' query; page list succeeded
description: Terminal command querying email via himalaya CLI
resource: agentmemory://observation/obs_my08d7he_f00bd1209b0b
tags: ["himalaya email CLI", "IMAP envelope search syntax", "command-line email client", "commandrun"]
timestamp: 2026-12-23T14:31:02.690031+00:00
source: agentmemory
session_id: local-4cd9e6d9765ecc8661b87e0ffd5ddaaf4eb22e00bf435d043673e7ca76a007ae
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to search unseen emails with himalaya, but the search subcommand rejected "unseen" as a query term, producing a parse error. The subsequent envelope list command for page 3 succeeded, displaying email metadata from 2026-12-22. This shows the correct himalaya search syntax must use supported filter terms rather than the keyword "unseen".

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default "unseen" --folder INBOX --page-size 30
- Search error: cannot parse search emails query `unseen --folder INBOX --page-size 30`; expected `not`, `date`, `after`, `from`, `to`, `subject`, `body`, `flag`, or nested filter
- Second command succeeded: himalaya envelope list --account default --page-size 40 --page 3 returned email headers (ID, FLAGS, SUBJECT, FROM, DATE, SIZE)
- Listed emails dated 2026-12-22 from senders including Veterans Benefits Administration, Politicrossing, Amazon.com, DAV, GoDaddy Renewals
- Overall status: ok, is_error: false, duration_ms: 2430, task_id: cron:4146a8cc1cca:9b23e0b5936649a7840d8d765533d95a

## Concepts
- himalaya email CLI
- IMAP envelope search syntax
- command-line email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
