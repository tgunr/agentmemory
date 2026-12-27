---
type: CommandRun
title: Read email via himalaya CLI and list mailboxes
description: Terminal command read message 370010 from default account and listed mailboxes for default and gmail accounts
resource: agentmemory://observation/obs_mxzd9znb_963a25b7cee7
tags: ["himalaya CLI email client", "Nextdoor notification email", "mailbox listing", "commandrun"]
timestamp: 2026-12-23T00:00:44.471771+00:00
source: agentmemory
session_id: local-acd04289c7d3964d41c2c2688ac94a44c7f3a0fffe1fdb2a108482d456f861a2
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI email client to read message 370010 from the default account, revealing a Nextdoor notification email about a side gig post by Nina Sandifer. The command then listed mailboxes for both default and gmail accounts. The operation completed successfully in 2645ms with secrets redacted in the output.

## Facts
- Tool: terminal, command ran /opt/homebrew/bin/himalaya message read 370010 --account default followed by mailbox list for default and gmail accounts
- Status: ok, duration_ms: 2645, no error
- Email read: From Northridge Recommendation Posts <reply@ss.email.nextdoor.com>, To davec@mac.com, Subject: SIDE GIG, Date: Tue, 22 Dec 2026 23:53:03 +0000
- Email body contains Nextdoor post content about a side gig going full time in spring, posted by Nina Sandifer
- Output contained [REDACTED_SECRET] placeholders where secrets were stripped from URLs
- Task ID: cron:4146a8cc1cca:7a42f5fc7fa94055958393383664db57

## Concepts
- himalaya CLI email client
- Nextdoor notification email
- mailbox listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
