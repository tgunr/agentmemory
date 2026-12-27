---
type: CommandRun
title: List mailboxes for Gmail and iCloud via himalaya
description: Enumerated available mail folders for both configured email accounts
resource: agentmemory://observation/obs_my0dqjlh_01965db23ea1
tags: ["email management", "himalaya CLI", "mailbox enumeration", "commandrun"]
timestamp: 2026-12-23T17:01:22.997026+00:00
source: agentmemory
session_id: local-d76a6bf6bee3e754eb919aa9d0a55b9d207eae65b6dc2f038cda3230900eaace
importance: 3
confidence: 1
---
# Summary

Ran himalaya to enumerate mailboxes for the gmail account and the default (iCloud) account. Both returned successfully, listing organized folders for personal email management. Output was truncated at 20 lines for Gmail and 25 for iCloud.

## Facts
- Gmail account mailboxes include: Arrive - Shipments, Deleted Messages, Developer, Developer/Factor, Developer/Xcode, Drafts, Factor, Flagged by Guardio, Gamemonitor, Guardio - Malicious, HAM, HOA, Inbox, Junk, Notes, Playnet (truncated at 20)
- iCloud/default account mailboxes include: Sent Items, Lowes, Eufy, Archive, Coupons, DIY/Tools, Returnz, Eviction, HOA, Unsubscribe, Apple Mail To Do, Sent, CNC/DMC, Serials, House, Sent Messages, Notes/Playnet, Rocketbook, Netdata, Real Estate, Texas (truncated at 25)
- Command completed successfully with exit code 0
- Tool: /opt/homebrew/bin/himalaya mailbox list

## Concepts
- email management
- himalaya CLI
- mailbox enumeration

_Importance: 3 · Confidence: 1_
