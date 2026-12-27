---
type: CommandRun
title: Listed email envelopes via himalaya CLI
description: Ran terminal command to check INBOX/Junk/Spam across default and gmail accounts
resource: agentmemory://observation/obs_my46vjgb_456f6be70309
tags: ["himalaya CLI", "email envelope listing", "IMAP mailbox inspection", "commandrun"]
timestamp: 2026-12-26T09:00:23.483180+00:00
source: agentmemory
session_id: local-a045fdcc4cfb3a966609d0bdfcfd26eee003f921608076548abe57958c44118e
importance: 4
confidence: 1
---
# Summary

A terminal command executed himalaya to enumerate recent email envelopes from two accounts across four mailboxes. The command completed successfully with no errors, displaying message headers in table format. This appears to be a routine email status check rather than a system change.

## Facts
- Tool: terminal, command ran /opt/homebrew/bin/himalaya envelope list for accounts default and gmail
- Folders checked: default INBOX, gmail INBOX, default Junk, gmail [Gmail]/Spam, each limited to 10 messages
- Status: ok, no error, duration 2801ms
- default INBOX contained 10 messages including Apple Upgrade emails, Sanoid/Syncoid monitoring alerts, cron job notifications, and other personal emails dated 2026-12-25 to 2026-12-26
- Output was table-formatted with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE

## Concepts
- himalaya CLI
- email envelope listing
- IMAP mailbox inspection

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
