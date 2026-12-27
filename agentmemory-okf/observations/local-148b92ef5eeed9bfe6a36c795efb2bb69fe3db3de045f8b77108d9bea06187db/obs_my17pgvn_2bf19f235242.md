---
type: CommandRun
title: Listed mailboxes for default and Gmail accounts via Himalaya
description: Terminal command queried himalaya mailbox lists for two accounts and succeeded
resource: agentmemory://observation/obs_my17pgvn_2bf19f235242
tags: ["Himalaya CLI", "mailbox listing", "email account management", "terminal command", "commandrun"]
timestamp: 2026-12-24T07:00:21.299995+00:00
source: agentmemory
session_id: local-148b92ef5eeed9bfe6a36c795efb2bb69fe3db3de045f8b77108d9bea06187db
importance: 2
confidence: 1
---
# Summary

A terminal command listed email mailbox folders for two Himalaya accounts, default and gmail. The successful listings provide the available folder names for later email search or retrieval.

## Facts
- Command ran /opt/homebrew/bin/himalaya mailbox list for account default and account gmail, with output limited by head -25.
- Command completed with status ok, exit code 0, and no error message in 1496 ms.
- Default account mailboxes returned: Sent Items, Lowes, Eufy, Archive, Coupons, DIY/Tools, Returnz, Eviction, HOA, Unsubscribe, Apple Mail To Do, Sent, CNC/DMC, Serials, House, Sent Messages, Notes/Playnet, Rocketbook, Netdata, Real Estate, Texas.
- Gmail account mailboxes returned: Arrive - Shipments, Deleted Messages, Developer, Developer/Factor, Developer/Xcode, Drafts, Factor, Flagged by Guardio, Gamemonitor, Guardio - Malicious, HAM, HOA, Inbox, Junk, Notes, Playnet, Receipts, Sent Messages, Serials, Unroll.me, Unsunscribe.

## Concepts
- Himalaya CLI
- mailbox listing
- email account management
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
