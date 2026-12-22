---
type: CommandRun
title: himalaya mailbox list for default and gmail accounts
description: Terminal command listing email mailboxes via himalaya CLI
resource: agentmemory://observation/obs_mxy9mtkl_7847fd66773c
tags: ["himalaya CLI", "email mailbox listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T05:30:58.485774+00:00
source: agentmemory
session_id: local-2db6ad0cb12e1a0a59941224a818391cc540163142e809abcb65ed270afce8be
importance: 2
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list mailboxes for two email accounts (default and gmail). The default account returned 17 mailboxes and gmail returned 21 mailboxes before head truncation. The operation completed successfully with no errors, indicating functional mailbox access for both accounts.

## Facts
- Command executed: /opt/homebrew/bin/himalaya mailbox list --account default and --account gmail, limited to 20 lines each with head
- Default account mailboxes include Sent Items, Lowes, Eufy, Archive, Coupons, DIY/Tools, Returnz, Eviction, HOA, Unsubscribe, Apple Mail To Do, Sent, CNC/DMC, Serials, House, Sent Messages
- Gmail account mailboxes include Arrive - Shipments, Deleted Messages, Developer, Developer/Factor, Developer/Xcode, Drafts, Factor, Flagged by Guardio, Gamemonitor, Guardio - Malicious, HAM, HOA, Inbox, Junk, Notes, Playnet
- Command completed successfully with exit code 0, status ok, duration 1792ms

## Concepts
- himalaya CLI
- email mailbox listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
