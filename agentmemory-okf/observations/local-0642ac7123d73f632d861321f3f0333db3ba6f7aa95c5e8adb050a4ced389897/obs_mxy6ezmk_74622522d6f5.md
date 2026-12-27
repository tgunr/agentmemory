---
type: CommandRun
title: Copied Mail Envelope Index and listed SQLite tables
description: Inspected macOS Mail database schema successfully
resource: agentmemory://observation/obs_mxy6ezmk_74622522d6f5
tags: ["SQLite", "macOS Mail Envelope Index", "database schema inspection", "commandrun"]
timestamp: 2026-12-22T04:00:54.236539+00:00
source: agentmemory
session_id: local-0642ac7123d73f632d861321f3f0333db3ba6f7aa95c5e8adb050a4ced389897
importance: 4
confidence: 1
---
# Summary

The command successfully duplicated the macOS Mail Envelope Index into a working SQLite file and listed its tables. This confirms the mail database is readable and exposes the expected Apple Mail schema tables.

## Facts
- Copied ~/Library/Mail/V10/MailData/Envelope Index to /Users/davec/.hermes/cache/scratch/envidx.sqlite
- sqlite3 .tables succeeded with exit code 0
- Tables include action_flags, action_labels, action_messages, additional_remote_content_links, address_metadata, addresses, attachments, brand_indicator_evidence, brand_indicators, and business_addresses

## Concepts
- SQLite
- macOS Mail Envelope Index
- database schema inspection

## Files
- `/Users/davec/.hermes/cache/scratch/envidx.sqlite`
- `~/Library/Mail/V10/MailData/Envelope Index`

_Importance: 4 · Confidence: 1_
