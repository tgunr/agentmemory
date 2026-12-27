---
type: CommandRun
title: Checked himalaya CLI version and email accounts
description: Ran terminal command to inspect himalaya installation and account list
resource: agentmemory://observation/obs_my22s0ky_d300503e9eea
tags: ["himalaya email client CLI", "IMAP SMTP account configuration", "コマンドラインメールクライアント", "commandrun"]
timestamp: 2026-12-24T21:30:08.242270+00:00
source: agentmemory
session_id: local-7e28686b95292eae7dd4ef05982f6e9b4c6106bac2b7cb7ebfe716d6e9fe785d
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to check the himalaya email client version and list configured accounts. The output confirms himalaya v2.1.0 with multiple backend features and two accounts: default (IMAP/SMTP, marked as default) and gmail (IMAP/SMTP). The command completed successfully with exit code 0.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Features enabled: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64
- Two accounts configured: default (imap, smtp, default=yes) and gmail (imap, smtp)
- Command exit code 0, no error

## Concepts
- himalaya email client CLI
- IMAP SMTP account configuration
- コマンドラインメールクライアント

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
