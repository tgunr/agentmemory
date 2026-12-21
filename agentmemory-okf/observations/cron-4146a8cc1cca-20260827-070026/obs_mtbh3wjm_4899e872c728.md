---
type: CommandRun
title: Gmail IMAP select testing reveals quoting requirement
description: Python script connected to imap.gmail.com:993 using Himalaya config credentials
resource: agentmemory://observation/obs_mtbh3wjm_4899e872c728
tags: ["IMAP4_SSL", "Gmail IMAP", "mailbox quoting", "imaplib", "Himalaya config", "commandrun"]
timestamp: 2026-08-27T12:02:41.345187+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260827_070026
importance: 4
confidence: 1
---
# Summary

A diagnostic script tested Gmail IMAP mailbox selection methods using credentials from the Himalaya config. It found that only quoted-bytes mailbox names work for select; plain strings produce parse errors and examine is unavailable. A search for messages since August 27, 2026 returned exactly one result in [Gmail]/All Mail.

## Facts
- Script reads ~/.config/himalaya/config.toml and extracts login and auth.cmd password via regex
- Connects via imaplib.IMAP4_SSL("imap.gmail.com", 993)
- select with string "[Gmail]/All Mail" fails: BAD Could not parse command
- examine command is unknown/not available on the connection
- select with bytes b'"[Gmail]/All Mail"' succeeds, mailbox contains 15607 messages
- search SINCE 27-Aug-2026 returns exactly 1 message

## Concepts
- IMAP4_SSL
- Gmail IMAP
- mailbox quoting
- imaplib
- Himalaya config

## Files
- `~/.config/himalaya/config.toml`

_Importance: 4 · Confidence: 1_
