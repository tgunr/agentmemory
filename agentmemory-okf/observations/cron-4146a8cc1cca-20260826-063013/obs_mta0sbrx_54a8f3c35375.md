---
type: CommandRun
title: Gmail IMAP mailbox listing and folder selection debug
description: Ran /tmp/dbg2.py to inspect Gmail folders via IMAP4_SSL
resource: agentmemory://observation/obs_mta0sbrx_54a8f3c35375
tags: ["IMAP4_SSL", "Gmail mailbox selection", "email header parsing", "commandrun"]
timestamp: 2026-08-26T11:38:01.241610+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260826_063013
importance: 4
confidence: 1
---
# Summary

A Python diagnostic script was executed to list Gmail IMAP mailboxes and select INBOX, [Gmail]/All Mail, and All Mail in order to enumerate message headers since 2026-08-25. The mailbox listing succeeded, revealing custom folders such as Developer/Factor and standard Gmail system folders, but selecting any folder failed—blocking message enumeration. Credentials embedded in the script were stripped from this record.

## Facts
- Created /tmp/dbg2.py connecting to imap.gmail.com:993 via IMAP4_SSL with SSL default context
- Mailbox list returned 28+ folders including Developer/Factor, Developer/Xcode, Factor, [Gmail]/All Mail, [Gmail]/Sent Mail, [Gmail]/Spam, [Gmail]/Trash, and Airmail subfolders
- INBOX selection printed "INBOX -> select failed OK" indicating unexpected select status
- [Gmail]/All Mail selection failed with BAD [b'Could not parse command']
- All Mail selection failed with BAD [b'Could not parse command']
- Message search for SINCE 25-Aug-2026 was not completed because folder selection failed for all targeted boxes

## Concepts
- IMAP4_SSL
- Gmail mailbox selection
- email header parsing

## Files
- `/tmp/dbg2.py`

_Importance: 4 · Confidence: 1_
