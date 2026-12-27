---
type: CommandRun
title: Himalaya email client version and account check
description: Terminal command executed via hook post_tool_call
resource: agentmemory://observation/obs_my3lfl5p_f17e149709ec
tags: ["email client", "Himalaya", "IMAP", "SMTP", "macOS aarch64", "cron", "commandrun"]
timestamp: 2026-12-25T23:00:07.261220+00:00
source: agentmemory
session_id: local-affc664f25132e3ca235314869e8c167d3b46575f8d00ab8c98bc95f6007bbd5
importance: 3
confidence: 1
---
# Summary

Ran a terminal command to check Himalaya version and list configured email accounts. Version 2.1.0 is installed on macOS aarch64 with multiple backend support. Two accounts are configured: a default IMAP/SMTP account and a Gmail IMAP/SMTP account.

## Facts
- Himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64
- Supported backends: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Two accounts configured: default (imap, smtp, default=yes) and gmail (imap, smtp)
- Command exit code 0, no error
- Task ID: cron:4146a8cc1cca:01493c20e3894fa7a9f43c0dfedce9ed

## Concepts
- email client
- Himalaya
- IMAP
- SMTP
- macOS aarch64
- cron

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
