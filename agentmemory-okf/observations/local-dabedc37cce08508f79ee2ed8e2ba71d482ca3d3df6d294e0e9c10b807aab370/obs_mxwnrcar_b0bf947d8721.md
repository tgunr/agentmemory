---
type: CommandRun
title: Listed Himalaya email mailboxes for default and gmail accounts
description: Terminal command listing mailboxes via himalaya CLI
resource: agentmemory://observation/obs_mxwnrcar_b0bf947d8721
tags: ["Himalaya email client", "email mailbox listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T02:30:51.651051+00:00
source: agentmemory
session_id: local-dabedc37cce08508f79ee2ed8e2ba71d482ca3d3df6d294e0e9c10b807aab370
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to list configured mailboxes for two email accounts (default and gmail). The command completed successfully, revealing the folder structure for each account, which is useful for understanding email organization and account setup.

## Facts
- Command iterated over accounts "default" and "gmail" using /opt/homebrew/bin/himalaya mailbox list --account
- Default account mailboxes include Sent Items, Lowes, Eufy, Archive, Coupons, DIY/Tools, Returnz, Eviction, HOA, Unsubscribe, Apple Mail To Do, Sent, CNC/DMC, Serials, House, Sent Messages
- Gmail account mailboxes include Arrive - Shipments, Deleted Messages, Developer, Developer/Factor, Developer/Xcode, Drafts, Factor, Flagged by Guardio, Gamemonitor, Guardio - Malicious, HAM, HOA, Inbox, Junk, Notes, Playnet
- Exit code: 0, duration: 1241ms, status: ok, no error message

## Concepts
- Himalaya email client
- email mailbox listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
