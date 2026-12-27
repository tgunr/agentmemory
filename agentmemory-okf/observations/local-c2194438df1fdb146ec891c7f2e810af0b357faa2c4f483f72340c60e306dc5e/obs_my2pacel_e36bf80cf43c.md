---
type: CommandRun
title: Himalaya email client version check and envelope list
description: Terminal command listing default account emails via himalaya v2.1.0
resource: agentmemory://observation/obs_my2pacel_e36bf80cf43c
tags: ["himalaya email client", "IMAP envelope listing", "terminal command execution", "cron job email monitoring", "commandrun"]
timestamp: 2026-12-25T08:00:14.925955+00:00
source: agentmemory
session_id: local-c2194438df1fdb146ec891c7f2e810af0b357faa2c4f483f72340c60e306dc5e
importance: 4
confidence: 1
---
# Summary

A terminal command was run to check himalaya version and list 20 envelopes from the default email account. The command succeeded, showing himalaya v2.1.0 on macos aarch64 with multiple protocol and backend features enabled. The envelope list displayed email IDs, subjects, senders, dates, and sizes from recent days, including system monitoring alerts, bank notifications, social media, and cron job reports.

## Facts
- himalaya v2.1.0 built for macos aarch64 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command executed: /opt/homebrew/bin/himalaya --version; echo "---"; /opt/homebrew/bin/himalaya envelope list --account default --page-size 20 2>&1 | head -40
- Command completed successfully in 2416ms with no error
- Envelope list returned 20 emails from senders including root, USAA, Instagram, cron jobs, and retailers
- Task ID: cron:4146a8cc1cca:d6f482df14584e0b82c8064fd45df3f5

## Concepts
- himalaya email client
- IMAP envelope listing
- terminal command execution
- cron job email monitoring

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
