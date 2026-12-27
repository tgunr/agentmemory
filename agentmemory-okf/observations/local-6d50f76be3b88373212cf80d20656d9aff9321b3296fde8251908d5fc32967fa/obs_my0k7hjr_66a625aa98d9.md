---
type: CommandRun
title: List iCloud Junk and Bulk Mail envelopes via himalaya
description: Routine mailbox check for Junk and Bulk Mail folders
resource: agentmemory://observation/obs_my0k7hjr_66a625aa98d9
tags: ["email triage", "himalaya CLI", "iCloud mailbox", "commandrun"]
timestamp: 2026-12-23T20:02:31.191295+00:00
source: agentmemory
session_id: local-6d50f76be3b88373212cf80d20656d9aff9321b3296fde8251908d5fc32967fa
importance: 2
confidence: 1
---
# Summary

A scheduled cron task listed recent iCloud Junk and Bulk Mail envelopes using himalaya. The Junk folder contained typical promotional and spam messages from various retailers and newsletters, all marked read/flagged. The Bulk Mail results were cut off by truncation.

## Facts
- Command used himalaya envelope list for account default, Junk mailbox (page-size 15) and Bulk Mail mailbox (page-size 5)
- Junk mailbox returned promotional/spam emails from senders including Legacybox, Speechelo, Nextdoor Local News, The Post Millennial, Kuna, Willis Supermarket, VEVOR Home Store, The Flyover, printpixel Studio, Russia’s Airfields Exploded, RNC AUDIT ALERT
- All listed Junk emails flagged with asterisk (*) and dated 2026-12-23
- Output was truncated after first 15 Junk entries; Bulk Mail section not visible in captured output

## Concepts
- email triage
- himalaya CLI
- iCloud mailbox

_Importance: 2 · Confidence: 1_
