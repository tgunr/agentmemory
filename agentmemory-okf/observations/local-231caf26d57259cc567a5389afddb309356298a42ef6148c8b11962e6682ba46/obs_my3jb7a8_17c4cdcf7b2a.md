---
type: CommandRun
title: Listed email mailboxes via himalaya for two accounts
description: Ran himalaya mailbox list for default and gmail accounts
resource: agentmemory://observation/obs_my3jb7a8_17c4cdcf7b2a
tags: ["himalaya email client", "mailbox listing", "IMAP", "terminal command", "commandrun"]
timestamp: 2026-12-25T22:00:43.424397+00:00
source: agentmemory
session_id: local-231caf26d57259cc567a5389afddb309356298a42ef6148c8b11962e6682ba46
importance: 2
confidence: 1
---
# Summary

A terminal command executed himalaya mailbox list for two email accounts (default and gmail), successfully retrieving mailbox listings. The default account shows 21 folders while Gmail shows approximately 30 folders including nested Airmail folders. The command completed without errors in 1317ms.

## Facts
- Command: /opt/homebrew/bin/himalaya mailbox list --account default and --account gmail
- Default account mailboxes: Sent Items, Lowes, Eufy, Archive, Coupons, DIY/Tools, Returnz, Eviction, HOA, Unsubscribe, Apple Mail To Do, Sent, CNC/DMC, Serials, House, Sent Messages, Notes/Playnet, Rocketbook, Netdata, Real Estate, Texas
- Gmail account mailboxes include Arrive - Shipments, Deleted Messages, Developer, Drafts, Inbox, Junk, Notes, Receipts, Sent Messages, Serials, Woodworking, and [Airmail] subfolders
- Exit code 0, duration 1317ms, no error

## Concepts
- himalaya email client
- mailbox listing
- IMAP
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
