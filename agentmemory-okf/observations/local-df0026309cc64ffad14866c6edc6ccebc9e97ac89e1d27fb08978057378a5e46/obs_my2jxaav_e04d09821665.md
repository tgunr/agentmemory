---
type: CommandRun
title: Checked Himalaya CLI version and configured email accounts
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_my2jxaav_e04d09821665
tags: ["Himalaya email client", "IMAP/SMTP", "macOS arm64", "commandrun"]
timestamp: 2026-12-25T05:30:07.591782+00:00
source: agentmemory
session_id: local-df0026309cc64ffad14866c6edc6ccebc9e97ac89e1d27fb08978057378a5e46
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to check the Himalaya email CLI version and list configured accounts. The command completed successfully with exit code 0, revealing version v2.1.0 on macOS aarch64 with multiple backend features enabled. Two accounts are configured: a default IMAP/SMTP account and a Gmail IMAP/SMTP account.

## Facts
- Himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64, git revision unknown
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Exit code: 0, no error
- Two accounts configured: "default" (imap, smtp, default=yes) and "gmail" (imap, smtp)

## Concepts
- Himalaya email client
- IMAP/SMTP
- macOS arm64

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
