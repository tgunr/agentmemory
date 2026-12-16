---
type: CommandRun
title: Search email envelopes via Himalaya
description: Using himalaya CLI to list recent email messages
resource: agentmemory://observation/obs_mxp1frfm_cbbb1f27ced8
tags: ["email client CLI", "himalaya", "envelope search", "IMAP/Mail metadata", "commandrun"]
timestamp: 2026-12-15T18:31:36.610770+00:00
source: agentmemory
session_id: local-eb68aa9046af4c36029cbe4f36b403a28f10de83580417e40b554850a8171b1b
importance: 3
confidence: 1
---
# Summary

The user executed a terminal command to search for email envelopes received after 2026-12-14 using the Himalaya mail client. This allows for inspection of recent email metadata and message IDs.

## Facts
- Command executed: /opt/homebrew/bin/himalaya envelope search --account default --page-size 50 --json "after 2026-12-14"
- Retrieved several email envelopes with IDs ranging from 368904 to 368919+
- Emails include subjects related to Houston Chronicle, MultiBuild via Thangs, TargetDailyNews, Ground News, and USAA
- Recipient email address is davec@mac.com

## Concepts
- email client CLI
- himalaya
- envelope search
- IMAP/Mail metadata

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
