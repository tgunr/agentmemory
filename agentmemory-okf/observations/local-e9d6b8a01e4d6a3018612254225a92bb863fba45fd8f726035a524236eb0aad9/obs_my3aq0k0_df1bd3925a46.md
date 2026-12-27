---
type: CommandRun
title: Himalaya email client lists envelopes and mailboxes for two accounts
description: Terminal command ran himalaya envelope list and mailbox list for default and gmail accounts
resource: agentmemory://observation/obs_my3aq0k0_df1bd3925a46
tags: ["himalaya email CLI", "email account enumeration", "mailbox listing", "IMAP mailbox management", "commandrun"]
timestamp: 2026-12-25T18:00:18.000193+00:00
source: agentmemory
session_id: local-e9d6b8a01e4d6a3018612254225a92bb863fba45fd8f726035a524236eb0aad9
importance: 3
confidence: 1
---
# Summary

A terminal command executed himalaya CLI to enumerate email envelopes and mailboxes across two accounts (default and gmail). The command succeeded, writing envelope JSON to temp files and printing mailbox listings showing both personal/custom folders (Lowes, Eufy, HOA) and standard Gmail folders (Inbox, Drafts, Junk, Sent).

## Facts
- Command used /opt/homebrew/bin/himalaya to list envelopes for default (page-size 40) and gmail (page-size 25) accounts, saving JSON to /tmp/tri_default.json and /tmp/tri_gmail.json
- Mailbox list output for default account shows 17 mailboxes including Sent Items, Lowes, Eufy, Archive, Coupons, DIY/Tools, Returnz, Eviction, HOA, Unsubscribe, Apple Mail To Do, Sent, CNC/DMC, Serials, House, Sent Messages
- Mailbox list output for gmail account shows 20+ mailboxes including Arrive - Shipments, Deleted Messages, Developer, Developer/Factor, Developer/Xcode, Drafts, Factor, Flagged by Guardio, Gamemonitor, Guardio - Malicious, HAM, HOA, Inbox, Junk, Notes, Playnet
- Command exit code was 0 with no error, duration 1439ms
- Task ID: cron:4146a8cc1cca:a2e2bc3a22d341f997a4a0c232fc8184

## Concepts
- himalaya email CLI
- email account enumeration
- mailbox listing
- IMAP mailbox management

## Files
- `/tmp/tri_default.json`
- `/tmp/tri_gmail.json`

_Importance: 3 · Confidence: 1_
