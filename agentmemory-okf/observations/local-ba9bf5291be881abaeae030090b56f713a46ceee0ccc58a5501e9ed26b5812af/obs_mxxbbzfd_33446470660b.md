---
type: CommandRun
title: List himalaya mailboxes for default and gmail accounts
description: Terminal command listing email folders via himalaya CLI
resource: agentmemory://observation/obs_mxxbbzfd_33446470660b
tags: ["himalaya email client", "IMAP mailbox listing", "電子メールメールボックス一覧", "commandrun"]
timestamp: 2026-12-21T13:30:45.913171+00:00
source: agentmemory
session_id: local-ba9bf5291be881abaeae030090b56f713a46ceee0ccc58a5501e9ed26b5812af
importance: 3
confidence: 1
---
# Summary

A terminal command listed mailbox folders for two email accounts (default and gmail) using the himalaya CLI. Both commands completed successfully with exit code 0, revealing the folder structure of each account for later reference or automation.

## Facts
- Command: /opt/homebrew/bin/himalaya mailbox list --account default and --account gmail, piped through head -20
- Default account mailboxes include: Sent Items, Lowes, Eufy, Archive, Coupons, DIY/Tools, Returnz, Eviction, HOA, Unsubscribe, Apple Mail To Do, Sent, CNC/DMC, Serials, House, Sent Messages
- Gmail account mailboxes include: Arrive - Shipments, Deleted Messages, Developer, Developer/Factor, Developer/Xcode, Drafts, Factor, Flagged by Guardio, Gamemonitor, Guardio - Malicious, HAM, HOA, Inbox, Junk, Notes, Playnet
- Exit code 0, no error, duration 3476ms, status ok
- Himalaya binary located at /opt/homebrew/bin/himalaya

## Concepts
- himalaya email client
- IMAP mailbox listing
- 電子メールメールボックス一覧

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
