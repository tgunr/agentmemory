---
type: CommandRun
title: Himalaya email client version check and envelope listing
description: Terminal command via post_tool_call hook
resource: agentmemory://observation/obs_mxyx6lzw_76f59f5198a9
tags: ["command-line email client", "IMAP/JMAP email", "himalaya", "commandrun"]
timestamp: 2026-12-22T16:30:12.956952+00:00
source: agentmemory
session_id: local-6aa965314b9926a884c9f15899326325a8a4df3c8f8affb76973599b68ec09bc
importance: 3
confidence: 1
---
# Summary

A terminal command verified the himalaya email client version and listed recent envelopes for the default account. Himalaya v2.1.0 is a macOS aarch64 build with support for IMAP, JMAP, Gmail, maildir, and other protocols. The command succeeded, returning envelope metadata such as sender, subject, date, and size for approximately 25 messages.

## Facts
- Himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya, built for macOS aarch64
- Build features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command ran: himalaya --version followed by himalaya envelope list --account default --page-size 25
- Terminal tool completed in 1915ms with status ok and no error
- Envelope output listed emails with IDs, flags, subjects, senders, dates, and sizes (e.g., ID 369975 from AAA Insurance)

## Concepts
- command-line email client
- IMAP/JMAP email
- himalaya

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
