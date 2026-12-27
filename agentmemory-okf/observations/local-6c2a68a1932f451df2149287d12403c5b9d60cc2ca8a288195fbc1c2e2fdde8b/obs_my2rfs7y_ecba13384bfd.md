---
type: CommandRun
title: himalaya envelope list pages 2-3 retrieved 50 emails
description: Terminal command listing email headers from default account
resource: agentmemory://observation/obs_my2rfs7y_ecba13384bfd
tags: ["himalaya email client", "IMAP envelope listing", "email headers", "commandrun"]
timestamp: 2026-12-25T09:00:27.934319+00:00
source: agentmemory
session_id: local-6c2a68a1932f451df2149287d12403c5b9d60cc2ca8a288195fbc1c2e2fdde8b
importance: 3
confidence: 1
---
# Summary

A terminal command used himalaya to list email envelopes from the default account, retrieving pages 2 and 3 with 25 items each. The command succeeded in 2202ms and returned a table of 50 emails all dated 2026-12-24 from various commercial and personal senders, demonstrating email client envelope browsing functionality.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope list --account default --page 2 --page-size 25 and page 3
- Duration: 2202ms, status: ok, no error
- Task ID: cron:4146a8cc1cca:c8475a2fd8eb48ada2e36f6856aaf6c4
- Output contains 50 email records across pages 2 and 3, all dated 2026-12-24
- Columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Sample senders: KSGadgets, Tractor Supply Company, USAA, Robinhood, service@paypal.com, Instagram, Apple, T-Mobile, MakeLoveNotPorn
- Output was JSON-escaped and truncated after row 370167

## Concepts
- himalaya email client
- IMAP envelope listing
- email headers

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
