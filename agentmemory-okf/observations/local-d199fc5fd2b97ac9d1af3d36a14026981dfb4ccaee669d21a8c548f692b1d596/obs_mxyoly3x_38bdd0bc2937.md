---
type: CommandRun
title: Himalaya version and account list retrieved
description: Terminal command executed on macOS
resource: agentmemory://observation/obs_mxyoly3x_38bdd0bc2937
tags: ["Himalaya email client", "IMAP SMTP", "terminal command", "commandrun"]
timestamp: 2026-12-22T12:30:11.949795+00:00
source: agentmemory
session_id: local-d199fc5fd2b97ac9d1af3d36a14026981dfb4ccaee669d21a8c548f692b1d596
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to check the Himalaya email client version and list configured accounts. The output confirms version 2.1.0 with multiple protocol backends and two email accounts using IMAP and SMTP, with the default account set as primary. This matters for understanding the email infrastructure available in the environment.

## Facts
- Himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64, git revision unknown
- Enabled backends: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Two accounts configured: default (imap, smtp, default=yes) and gmail (imap, smtp)
- Command exit code 0, no error

## Concepts
- Himalaya email client
- IMAP SMTP
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
