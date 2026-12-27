---
type: CommandRun
title: himalaya mail envelope listing for default account
description: Cron task invoked himalaya v2.1.0 to list recent email envelopes
resource: agentmemory://observation/obs_mxznz2rz_51ffe5d27cd1
tags: ["himalaya CLI", "mail envelope listing", "IMAP/SMTP mail client", "cron automation", "commandrun"]
timestamp: 2026-12-23T05:00:11.087050+00:00
source: agentmemory
session_id: local-15cdfcf9ec4e5703f91bbb23b672f3978d6598bf1f9f9209870790d88e79805b
importance: 2
confidence: 1
---
# Summary

A scheduled cron job used the himalaya CLI to list the most recent mail envelopes for the default account. The output shows an inbox mix of system backup notifications, security alerts, shipping confirmations and newsletters, providing context for mailbox monitoring.

## Facts
- himalaya v2.1.0 built with smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir and pimdir support for macOS aarch64
- Command listed 15 envelopes for account "default"; newest message ID 370017 dated 2026-12-23 04:48+00:00, subject "My Message of the Day: 'Bill O'Reilly Remembers Clint Eastwood with Leland Vittert'" from Bill O'Reilly, size 21.76 KiB
- Cron notifications from davec@carltontc.com reference /usr/local/bin/syncoid-runner --cleanup for datasets rpool/ROOT/pve-1, dpool, alpha/music, beta/zips and alpha/documentation
- Other mail includes a Smithery Security Team notice, a Klarna payment email, Amazon shipping/delivered notifications, a Nextdoor "STOP!!" alert, and political/news newsletters from Houston Chronicle, Rep. Luttrell and Brandon Gill for Congress
- Command completed successfully with status ok and duration 1658 ms under cron task 4146a8cc1cca

## Concepts
- himalaya CLI
- mail envelope listing
- IMAP/SMTP mail client
- cron automation

_Importance: 2 · Confidence: 1_
