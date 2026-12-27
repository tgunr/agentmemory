---
type: CommandRun
title: Extracted .emlx email body via Python
description: Parsed Apple Mail message from ~/Library/Mail/V10...
resource: agentmemory://observation/obs_mtkaq5mq_ff1f37f0df72
tags: ["email parsing", ".emlx format", "Apple Mail storage", "MIME quoted-printable decoding", "Kickstarter", "PledgeBox", "commandrun"]
timestamp: 2026-09-02T16:13:57.885866+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 3
confidence: 1
---
# Summary

A Python one-liner was executed to read and decode an Apple Mail .emlx file containing a Kickstarter campaign update. The script successfully extracted and cleaned the email body text, revealing a Tilswall Hornet campaign closure notice about payment processing and a PledgeBox fulfillment survey, though the header parsing returned None values because the byte split landed on a MIME boundary rather than the header/body divider.

## Facts
- Command ran in directory ~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F
- Target file: INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/8/2/1/Messages/128425.emlx
- Python script used email module, quopri, and regex to strip HTML and decode quoted-printable body
- Headers (Subject, From, Date) printed as None due to splitting raw bytes at first b'\n\n' which hit a MIME boundary instead of header/body separator
- Extracted body is a Kickstarter update from Tilswall dated Apr 10, 2026 titled "Campaign Officially Closed & Payment Reminder | Tilswall Hornet"
- Email content: campaign wrapped up, batch payments processed, failed payments secured at original Super Early Bird price, official post-campaign survey sent via PledgeBox
- Exit code 0, no errors

## Concepts
- email parsing
- .emlx format
- Apple Mail storage
- MIME quoted-printable decoding
- Kickstarter
- PledgeBox

## Files
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/INBOX.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/8/2/1/Messages/128425.emlx`

_Importance: 3 · Confidence: 1_
