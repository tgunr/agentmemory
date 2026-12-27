---
type: CommandRun
title: Himalaya mailbox list for default and gmail accounts
description: Retrieved mailbox folders for two email accounts
resource: agentmemory://observation/obs_my44qjkz_aa249e54bfa7
tags: ["himalaya email CLI", "mailbox listing", "commandrun"]
timestamp: 2026-12-26T08:00:31.139462+00:00
source: agentmemory
session_id: local-651e0c6b7c16f5b5e8ca2a56e683fc1a617aac75761124529c46ed8ff6fbe232
importance: 2
confidence: 1
---
# Summary

Queried himalaya CLI for mailbox folders across the default and gmail accounts. Both returned successfully with a mix of standard and custom folders. The default account lacks an Inbox entry in the first 20 results, while gmail includes Inbox and Junk folders.

## Facts
- Default account mailboxes include: Sent Items, Lowes, Eufy, Archive, Coupons, DIY/Tools, Returnz, Eviction, HOA, Unsubscribe, Apple Mail To Do, Sent, CNC/DMC, Serials, House, Sent Messages
- Gmail account mailboxes include: Arrive - Shipments, Deleted Messages, Developer, Developer/Factor, Developer/Xcode, Drafts, Factor, Flagged by Guardio, Gamemonitor, Guardio - Malicious, HAM, HOA, Inbox, Junk, Notes, Playnet, Receipts, Sent Messages, Serials, Unroll.me, Unsunscribe
- Tool: /opt/homebrew/bin/himalaya; exit code 0; duration 1129ms

## Concepts
- himalaya email CLI
- mailbox listing

_Importance: 2 · Confidence: 1_
