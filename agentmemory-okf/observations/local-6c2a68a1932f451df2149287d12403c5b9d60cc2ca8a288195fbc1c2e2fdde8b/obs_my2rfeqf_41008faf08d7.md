---
type: CommandRun
title: Himalaya email client version and account check
description: Terminal command to check himalaya version and configured accounts
resource: agentmemory://observation/obs_my2rfeqf_41008faf08d7
tags: ["email client", "himalaya", "IMAP", "SMTP", "terminal command", "macOS", "commandrun"]
timestamp: 2026-12-25T09:00:10.455597+00:00
source: agentmemory
session_id: local-6c2a68a1932f451df2149287d12403c5b9d60cc2ca8a288195fbc1c2e2fdde8b
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to verify the himalaya email client installation and list configured accounts. The output confirms version 2.1.0 with multiple backend support on macOS aarch64, and two accounts are configured with 'default' set as the default account using IMAP/SMTP backends.

## Facts
- Himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64, backends: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Two accounts configured: default (imap, smtp, default=yes) and gmail (imap, smtp)
- Command exit code 0, duration 1466ms, status ok

## Concepts
- email client
- himalaya
- IMAP
- SMTP
- terminal command
- macOS

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
