---
type: CommandRun
title: Checked himalaya version and listed default account email envelopes
description: Terminal command ran himalaya v2.1.0 and displayed 15 recent envelopes
resource: agentmemory://observation/obs_mxvtq85t_3e9ce8a1924c
tags: ["himalaya email client", "email envelope listing", "IMAP", "commandrun"]
timestamp: 2026-12-20T12:30:11.152733+00:00
source: agentmemory
session_id: local-e7479501b4bfed684bcb06454bb1a37daeb0416beaf186a6b204c762ab41208d
importance: 3
confidence: 1
---
# Summary

Ran himalaya to check its version and list recent email envelopes from the default account. The output confirms himalaya v2.1.0 with IMAP/SMTP/JMAP support on macOS aarch64, and displays 15 envelopes ranging from newsletters to system monitoring cron emails dated 2026-12-20.

## Facts
- himalaya v2.1.0 is installed at /opt/homebrew/bin/himalaya
- Build: macos aarch64, features: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Command listed envelopes for account "default" with page size 15
- Most recent email ID 369780: "I Bought the ANTI-MacBook One Year Ago..." from Michael Swengel / Medium Daily Digest, 2026-12-20 12:20+00:00, 102.40 KiB
- Other emails include newsletters (Kickstargogo, Internxt, Harvey Tools, Amazon, Wikiloc), cron job reports from davec@carltontc.com, and Sanoid/Syncoid monitoring alerts from root
- Exit code 0, no errors

## Concepts
- himalaya email client
- email envelope listing
- IMAP

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
