---
type: CommandRun
title: Himalaya v2.1.0 version check and envelope listing
description: Terminal command listing email envelopes from default account
resource: agentmemory://observation/obs_mxx0lgkk_f484075c96ad
tags: ["himalaya", "email client", "IMAP", "terminal command", "commandrun"]
timestamp: 2026-12-21T08:30:12.260023+00:00
source: agentmemory
session_id: local-f361765de6802b96c2953d5e32e77d45d873e9fa5a830473564021ff1270204b
importance: 3
confidence: 1
---
# Summary

The terminal tool executed a himalaya command to check the version and list email envelopes from the default account. Himalaya v2.1.0 is installed on macOS aarch64 with support for multiple mail protocols including IMAP, SMTP, JMAP, and Gmail. The envelope listing successfully retrieved 15 recent email headers, showing senders, subjects, dates, and sizes.

## Facts
- Ran /opt/homebrew/bin/himalaya --version and envelope list for account default with page-size 15
- Himalaya version 2.1.0 built for macos aarch64 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command completed successfully with status ok and no error in 2316ms
- Listed email envelopes including subjects from Ollama, root, Harbor Freight, FedEx, PwnCNC, and cron jobs
- Most recent envelope ID 369828 from Ollama dated 2026-12-21 07:59+00:00 about Mistral 5 Nano and Flash models

## Concepts
- himalaya
- email client
- IMAP
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
