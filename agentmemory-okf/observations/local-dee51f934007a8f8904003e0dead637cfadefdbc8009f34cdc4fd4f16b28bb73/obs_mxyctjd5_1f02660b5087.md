---
type: CommandRun
title: Check himalaya email client version and accounts
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_mxyctjd5_1f02660b5087
tags: ["himalaya email client", "IMAP SMTP account configuration", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T07:00:10.697488+00:00
source: agentmemory
session_id: local-dee51f934007a8f8904003e0dead637cfadefdbc8009f34cdc4fd4f16b28bb73
importance: 3
confidence: 1
---
# Summary

A terminal command checked the himalaya email client version and listed configured accounts. Himalaya v2.1.0 is installed on macos aarch64 with IMAP, SMTP, JMAP, and Gmail support. Two accounts exist: a default IMAP/SMTP account and a Gmail IMAP/SMTP account, confirming the email client is configured and operational.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64, features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Two accounts configured: default (imap, smtp, default=yes) and gmail (imap, smtp)
- Command exit code 0, duration 1059ms, no error

## Concepts
- himalaya email client
- IMAP SMTP account configuration
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
