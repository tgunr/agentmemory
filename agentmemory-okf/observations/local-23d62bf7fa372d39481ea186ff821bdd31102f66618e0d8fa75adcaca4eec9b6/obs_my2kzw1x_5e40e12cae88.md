---
type: CommandRun
title: himalaya v2.1.0 version and account list
description: Terminal check of himalaya CLI version and configured email accounts
resource: agentmemory://observation/obs_my2kzw1x_5e40e12cae88
tags: ["himalaya email CLI", "email account configuration", "IMAP SMTP", "commandrun"]
timestamp: 2026-12-25T06:00:08.709719+00:00
source: agentmemory
session_id: local-23d62bf7fa372d39481ea186ff821bdd31102f66618e0d8fa75adcaca4eec9b6
importance: 3
confidence: 1
---
# Summary

A terminal command ran himalaya --version and himalaya account list to inspect the email CLI. The tool is version 2.1.0 on macOS aarch64 with multiple backend features compiled in. Two accounts are configured: a default IMAP/SMTP account and a Gmail IMAP/SMTP account.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya, build macos aarch64
- Compiled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Two accounts configured: default (imap, smtp, default=yes) and gmail (imap, smtp, default=no)
- Command exited with code 0, no error

## Concepts
- himalaya email CLI
- email account configuration
- IMAP SMTP

_Importance: 3 · Confidence: 1_
