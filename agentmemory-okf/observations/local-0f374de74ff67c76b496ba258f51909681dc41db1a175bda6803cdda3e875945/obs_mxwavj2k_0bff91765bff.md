---
type: CommandRun
title: himalaya version check and envelope list
description: Terminal command listing 15 emails from default account
resource: agentmemory://observation/obs_mxwavj2k_0bff91765bff
tags: ["himalaya email client", "IMAP envelope listing", "cron email processing", "commandrun"]
timestamp: 2026-12-20T20:30:12.044427+00:00
source: agentmemory
session_id: local-0f374de74ff67c76b496ba258f51909681dc41db1a175bda6803cdda3e875945
importance: 3
confidence: 1
---
# Summary

A terminal command executed himalaya to print its version and list the 15 most recent email envelopes from the default account. The command succeeded, returning version info plus a table of messages with subjects, senders, dates, and sizes dated 2026-12-20. This appears to be part of a cron-driven email processing workflow.

## Facts
- himalaya v2.1.0 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64, git revision unknown
- Ran: /opt/homebrew/bin/himalaya envelope list --account default --page-size 15
- Listed 15 envelopes (IDs 369799-369813) from 2026-12-20
- Exit code 0, no error, duration 2199 ms
- Task ID: cron:4146a8cc1cca:f647c211c6674ff98ea630cc0214045f

## Concepts
- himalaya email client
- IMAP envelope listing
- cron email processing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
