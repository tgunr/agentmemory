---
type: CommandRun
title: List himalaya mailboxes for default and gmail accounts
description: Terminal command listing email folders via himalaya CLI
resource: agentmemory://observation/obs_my3pqcqk_c695d20d64e2
tags: ["himalaya CLI", "email mailbox listing", "IMAP account configuration", "commandrun"]
timestamp: 2026-12-26T01:00:28.028289+00:00
source: agentmemory
session_id: local-8b693cfe6c83c7ab52f13bb6fc8248a98b532e13610c80b37a1ed544c77394ef
importance: 3
confidence: 1
---
# Summary

A terminal command was run to list email mailboxes using the himalaya CLI for both the default and gmail accounts. The command completed successfully, returning folder listings for each account, showing personal, work, and service-specific mailboxes such as Lowes, HOA, Developer/Factor, and Guardio categories.

## Facts
- Command used: /opt/homebrew/bin/himalaya mailbox list --account default and --account gmail
- Default account mailboxes include: Sent Items, Lowes, Eufy, Archive, Coupons, DIY/Tools, Returnz, Eviction, HOA, Unsubscribe, Apple Mail To Do, Sent, CNC/DMC, Serials, House, Sent Messages, Notes/Playnet, Rocketbook, Netdata, Real Estate, Texas
- Gmail account mailboxes include: Arrive - Shipments, Deleted Messages, Developer, Developer/Factor, Developer/Xcode, Drafts, Factor, Flagged by Guardio, Gamemonitor, Guardio - Malicious, HAM, HOA, Inbox, Junk, Notes, Playnet, Receipts, Sent Messages, Serials, Unroll.me, Unsunscribe
- Command executed successfully with exit code 0, no error output
- Task ID: cron:4146a8cc1cca:cfb80f196347467ab3914b330d38c2a9

## Concepts
- himalaya CLI
- email mailbox listing
- IMAP account configuration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
