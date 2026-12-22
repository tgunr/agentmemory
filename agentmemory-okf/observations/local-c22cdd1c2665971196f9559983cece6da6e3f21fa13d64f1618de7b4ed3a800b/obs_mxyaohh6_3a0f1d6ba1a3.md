---
type: CommandRun
title: Himalaya email CLI version check and envelope list
description: Terminal command listing 20 recent email envelopes from default account
resource: agentmemory://observation/obs_mxyaohh6_3a0f1d6ba1a3
tags: ["himalaya email CLI", "envelope list", "macOS aarch64", "commandrun"]
timestamp: 2026-12-22T06:00:15.738717+00:00
source: agentmemory
session_id: local-c22cdd1c2665971196f9559983cece6da6e3f21fa13d64f1618de7b4ed3a800b
importance: 5
confidence: 1
---
# Summary

Executed a terminal command to check the himalaya email CLI version and list the first 20 envelopes from the default account. The output confirmed himalaya v2.1.0 with multiple protocol backends running on macOS aarch64, and displayed a table of recent emails including cron job notifications, marketing messages, and security digests. This establishes the available email tooling and recent mailbox state for the session.

## Facts
- Himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya on macOS aarch64
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command ran: himalaya --version; himalaya envelope list --account default --page-size 20 | head -40
- Retrieved 20 email envelopes with IDs, flags, subjects, senders, dates, and sizes
- Sample senders include Harbor Freight, davec@carltontc.com cron jobs, D-Wave, Houston Chronicle, Aikido Security, Amazon, Prime Video
- Command completed successfully in 3029 ms with no error

## Concepts
- himalaya email CLI
- envelope list
- macOS aarch64

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
