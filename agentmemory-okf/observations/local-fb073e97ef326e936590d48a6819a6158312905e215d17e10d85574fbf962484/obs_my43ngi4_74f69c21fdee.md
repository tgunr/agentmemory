---
type: CommandRun
title: Check Himalaya email client version and accounts
description: Routine CLI availability check
resource: agentmemory://observation/obs_my43ngi4_74f69c21fdee
tags: ["himalaya CLI", "email client", "IMAP SMTP", "commandrun"]
timestamp: 2026-12-26T07:30:07.564113+00:00
source: agentmemory
session_id: local-fb073e97ef326e936590d48a6819a6158312905e215d17e10d85574fbf962484
importance: 2
confidence: 1
---
# Summary

Ran a version and account-list command against the Himalaya CLI to confirm the tool is installed and configured. Both the default and gmail accounts are available over IMAP/SMTP, so email operations can proceed.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64, backends include smtp, imap, jmap, gmail, msgraph, maildir, pimdir
- Two accounts configured: "default" (imap, smtp, marked default) and "gmail" (imap, smtp)

## Concepts
- himalaya CLI
- email client
- IMAP SMTP

_Importance: 2 · Confidence: 1_
