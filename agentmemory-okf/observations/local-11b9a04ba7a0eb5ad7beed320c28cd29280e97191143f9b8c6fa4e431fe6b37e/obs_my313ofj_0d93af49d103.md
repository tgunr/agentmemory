---
type: CommandRun
title: List himalaya mailboxes for default and gmail accounts
description: Terminal command executed via post_tool_call hook
resource: agentmemory://observation/obs_my313ofj_0d93af49d103
tags: ["himalaya email client", "mailbox CLI", "IMAP folders", "commandrun"]
timestamp: 2026-12-25T13:30:59.311350+00:00
source: agentmemory
session_id: local-11b9a04ba7a0eb5ad7beed320c28cd29280e97191143f9b8c6fa4e431fe6b37e
importance: 3
confidence: 1
---
# Summary

A terminal command listed mailbox folders for two himalaya email accounts (default and gmail) using the himalaya CLI. Both commands executed successfully with exit code 0 and no errors, completing in 1489ms. The output reveals folder structures for personal email organization across both accounts.

## Facts
- Ran: /opt/homebrew/bin/himalaya mailbox list --account default 2>&1 | cut -c1-100 | head -20
- Ran: /opt/homebrew/bin/himalaya mailbox list --account gmail 2>&1 | cut -c1-100 | head -20
- Default account mailboxes include: Sent Items, Lowes, Eufy, Archive, Coupons, DIY/Tools, Returnz, Eviction, HOA, Unsubscribe, Apple Mail To Do, Sent, CNC/DMC, Serials, House, Sent Messages
- Gmail account mailboxes include: Arrive - Shipments, Deleted Messages, Developer, Developer/Factor, Developer/Xcode, Drafts, Factor, Flagged by Guardio, Gamemonitor, Guardio - Malicious, HAM, HOA, Inbox, Junk, Notes, Playnet
- Command completed successfully: exit_code 0, status ok, duration_ms 1489, no error

## Concepts
- himalaya email client
- mailbox CLI
- IMAP folders

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
