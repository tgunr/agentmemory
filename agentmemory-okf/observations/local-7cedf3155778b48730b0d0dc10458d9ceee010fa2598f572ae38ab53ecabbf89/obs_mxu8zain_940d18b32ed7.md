---
type: CommandRun
title: Listed mailboxes via himalaya for default and gmail accounts
description: Cron task inspected local mail folder structure using the himalaya CLI
resource: agentmemory://observation/obs_mxu8zain_940d18b32ed7
tags: ["himalaya CLI", "mailbox listing", "email folder taxonomy", "commandrun"]
timestamp: 2026-12-19T10:01:35.999807+00:00
source: agentmemory
session_id: local-7cedf3155778b48730b0d0dc10458d9ceee010fa2598f572ae38ab53ecabbf89
importance: 2
confidence: 1
---
# Summary

The terminal command successfully listed mail folders for two himalaya accounts, revealing the available mailbox taxonomy. This establishes where mail is organized and can guide future mail search or retrieval.

## Facts
- Executed /opt/homebrew/bin/himalaya mailbox list for account default and account gmail; command exited 0 with no error.
- Default account mailboxes include Sent Items, Lowes, Eufy, Archive, Coupons, DIY/Tools, Returnz, Eviction, HOA, Unsubscribe, Apple Mail To Do, Sent, CNC/DMC, Serials, House, and Sent Messages.
- gmail account mailboxes include Arrive - Shipments, Deleted Messages, Developer, Developer/Factor, Developer/Xcode, Drafts, Factor, Flagged by Guardio, Gamemonitor, Guardio - Malicious, HAM, HOA, Inbox, Junk, Notes, and Playnet.
- Both outputs were limited to the first 20 lines by head -20, so the mailbox list may be partial.
- Observation duration was 1627 ms within cron task 4146a8cc1cca.

## Concepts
- himalaya CLI
- mailbox listing
- email folder taxonomy

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
