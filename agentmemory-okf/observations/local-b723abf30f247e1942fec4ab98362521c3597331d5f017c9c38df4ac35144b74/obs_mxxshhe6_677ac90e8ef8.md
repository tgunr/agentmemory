---
type: CommandRun
title: himalaya mailbox list for gmail and default accounts
description: Listed mailboxes via /opt/homebrew/bin/himalaya CLI
resource: agentmemory://observation/obs_mxxshhe6_677ac90e8ef8
tags: ["himalaya CLI", "email mailbox listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T21:30:55.950324+00:00
source: agentmemory
session_id: local-b723abf30f247e1942fec4ab98362521c3597331d5f017c9c38df4ac35144b74
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list mailboxes for the gmail and default email accounts. Both commands succeeded with exit code 0 and returned tables of mailbox IDs and names for each account, providing visibility into the configured mail folder structure.

## Facts
- Tool: terminal, command ran /opt/homebrew/bin/himalaya mailbox list --account gmail and /opt/homebrew/bin/himalaya mailbox list --account default
- Exit code 0, status ok, no error, duration 1612ms
- Gmail mailboxes listed: Arrive - Shipments, Deleted Messages, Developer, Developer/Factor, Developer/Xcode, Drafts, Factor, Flagged by Guardio, Gamemonitor, Guardio - Malicious, HAM, HOA, Inbox, Junk, Notes, Playnet, Receipts, Sent Messages, Serials, Unroll.me, Unsunscribe
- Default account mailboxes listed: Sent Items, Lowes, Eufy, Archive, Coupons, DIY/Tools, Returnz, Eviction, HOA, Unsubscribe, Apple Mail To Do, Sent, CNC/DMC, Serials, House, Sent Messages, Notes/Playnet, Rocketbook, Netdata, Real Estate, Texas
- Task ID: cron:4146a8cc1cca:6516e5d21b29449a8ccc25248cef18ad

## Concepts
- himalaya CLI
- email mailbox listing
- terminal command execution

_Importance: 3 · Confidence: 1_
