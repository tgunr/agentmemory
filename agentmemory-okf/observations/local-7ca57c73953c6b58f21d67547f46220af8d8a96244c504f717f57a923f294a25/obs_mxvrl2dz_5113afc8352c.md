---
type: CommandRun
title: Himalaya CLI version and envelope list
description: Terminal command checked himalaya version and listed recent emails
resource: agentmemory://observation/obs_mxvrl2dz_5113afc8352c
tags: ["himalaya email client", "CLI email management", "IMAP/SMTP", "correo electrónico", "commandrun"]
timestamp: 2026-12-20T11:30:11.158406+00:00
source: agentmemory
session_id: local-7ca57c73953c6b58f21d67547f46220af8d8a96244c504f717f57a923f294a25
importance: 3
confidence: 1
---
# Summary

A terminal command was run to check the himalaya email client version and list recent envelopes from the default account. The output confirms himalaya v2.1.0 with multiple backend protocols enabled, followed by a table of email IDs, subjects, senders, dates, and sizes from late December 2026.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64, git revision unknown
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Listed 25 envelopes from default account via `himalaya envelope list --page-size 25`
- Recent emails include cron syncoid-runner alerts, marketing emails, Apple subscription renewal, Cloudflare certificate alert, and Amazon shipping notice
- Output was truncated after approximately 18 email rows

## Concepts
- himalaya email client
- CLI email management
- IMAP/SMTP
- correo electrónico

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
