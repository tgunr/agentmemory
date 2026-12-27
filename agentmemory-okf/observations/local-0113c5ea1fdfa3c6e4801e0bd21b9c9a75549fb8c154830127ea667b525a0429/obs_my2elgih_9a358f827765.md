---
type: CommandRun
title: Listed Himalaya mailboxes for default and gmail accounts
description: Terminal command ran successfully with exit code 0
resource: agentmemory://observation/obs_my2elgih_9a358f827765
tags: ["himalaya CLI", "email mailbox listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-25T03:00:57.689242+00:00
source: agentmemory
session_id: local-0113c5ea1fdfa3c6e4801e0bd21b9c9a75549fb8c154830127ea667b525a0429
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to list mailboxes using the himalaya CLI for both the default and gmail email accounts. The command completed successfully, returning structured tables of mailbox IDs and names for each account, providing visibility into the user's email folder organization.

## Facts
- Command used: /opt/homebrew/bin/himalaya mailbox list --account default and --account gmail
- Default account mailboxes include: Sent Items, Lowes, Eufy, Archive, Coupons, DIY/Tools, Returnz, Eviction, HOA, Unsubscribe, Apple Mail To Do, Sent, CNC/DMC, Serials, House, Sent Messages
- Gmail account mailboxes include: Arrive - Shipments, Deleted Messages, Developer, Developer/Factor, Developer/Xcode, Drafts, Factor, Flagged by Guardio, Gamemonitor, Guardio - Malicious, HAM, HOA, Inbox, Junk, Notes, Playnet
- Command duration was 1484 ms with no error message

## Concepts
- himalaya CLI
- email mailbox listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
