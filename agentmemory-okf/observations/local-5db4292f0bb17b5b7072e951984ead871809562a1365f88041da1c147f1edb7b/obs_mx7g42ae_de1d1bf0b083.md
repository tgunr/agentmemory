---
type: file_write
title: Python script for Apple Mail database analysis
description: Wrote script querying Envelope Index SQLite DB and .emlx files
resource: agentmemory://observation/obs_mx7g42ae_de1d1bf0b083
tags: ["Apple Mail database analysis", "SQLite query", ".emlx file parsing", "メールフィルタリング", "file_write"]
timestamp: 2026-12-03T11:02:33.878201+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 5
confidence: 1
---
# Summary

A Python script was written to analyze Apple Mail's V10 Envelope Index database and associated .emlx files. It retrieves recent messages from three specific mailboxes, joins sender and subject tables, falls back to .emlx header parsing when sender is missing, and classifies results into deadline, personal, and unread non-noise categories using regex noise filters.

## Facts
- Script targets Apple Mail V10 database at /Users/davec/Library/Mail/V10/MailData/Envelope Index
- Queries messages where deleted=0, date_received > 1789277483, mailbox IN (3,4,102)
- Mailbox ID mapping: 3=davec@mac.com INBOX, 4=davec@polymicro.net AllMail, 102=carltontechconsulting@gmail.com AllMail
- Builds rowid-to-.emlx path index by walking /Users/davec/Library/Mail/V10
- Extracts sender from sender_addresses table or falls back to parsing .emlx RFC822 headers
- Categorizes messages: deadline subjects, personal senders (known emails + icloud/mac/hotmail/juno/yahoo domains), and unread non-noise
- Noise filtering uses regex on subject (unsubscribe, receipt, invoice, etc.) and sender (noreply, mailer-daemon, etc.)
- Tool call completed successfully in 19ms with no error

## Concepts
- Apple Mail database analysis
- SQLite query
- .emlx file parsing
- メールフィルタリング

## Files
- `/Users/davec/Library/Mail/V10/MailData/Envelope Index`
- `/Users/davec/Library/Mail/V10`

_Importance: 5 · Confidence: 1_
