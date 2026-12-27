---
type: CommandRun
title: himalaya email envelope list via terminal
description: Ran himalaya v2.1.0 to list email envelopes for default account
resource: agentmemory://observation/obs_my40fsoz_04ec77d31e20
tags: ["himalaya email client", "email envelope listing", "IMAP/JMAP mail access", "commandrun"]
timestamp: 2026-12-26T06:00:11.267011+00:00
source: agentmemory
session_id: local-3f3c00f57143fcc65794348ee5c91f1d2edb6d0269e0ab5d6b56de1d6c56c20c
importance: 4
confidence: 1
---
# Summary

The terminal ran himalaya to inspect the email client version and list recent envelopes from the default account. The tool returned version info and a table of 25 emails with ID, flags, subject, from, date, and size columns, confirming himalaya is operational and configured with IMAP/JMAP support.

## Facts
- himalaya version 2.1.0 built for macOS aarch64 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command executed: /opt/homebrew/bin/himalaya --version followed by envelope list --account default --page-size 25 | head -60
- Command completed successfully with status ok and duration 3126ms
- First visible email ID 370274 from Apple Store dated 2026-12-26 05:00+00:00, subject "Your shipment is on its way. Order No. W1657508753"
- Output truncated after 13 email rows showing IDs 370274 down to 370260

## Concepts
- himalaya email client
- email envelope listing
- IMAP/JMAP mail access

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
