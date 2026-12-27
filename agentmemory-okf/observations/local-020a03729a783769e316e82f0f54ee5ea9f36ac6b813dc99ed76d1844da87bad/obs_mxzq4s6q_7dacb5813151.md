---
type: CommandRun
title: Listed himalaya mailboxes for default and gmail accounts
description: Ran himalaya mailbox list via terminal for two email accounts
resource: agentmemory://observation/obs_mxzq4s6q_7dacb5813151
tags: ["himalaya email client", "mailbox enumeration", "IMAP folder listing", "commandrun"]
timestamp: 2026-12-23T06:00:36.530223+00:00
source: agentmemory
session_id: local-020a03729a783769e316e82f0f54ee5ea9f36ac6b813dc99ed76d1844da87bad
importance: 2
confidence: 1
---
# Summary

Enumerated IMAP mailbox folders for two email accounts using the himalaya CLI tool. The default account contains vendor and personal folders (Lowes, Eufy, Amazon, Texas, Real Estate), while the gmail account contains system and nested folders ([Airmail], Developer/Xcode, Flagged by Guardio). Both listings completed successfully with exit code 0.

## Facts
- Executed: /opt/homebrew/bin/himalaya mailbox list --account default and --account gmail
- Default account mailboxes include: Sent Items, Lowes, Eufy, Archive, Coupons, DIY/Tools, Returnz, Eviction, HOA, Unsubscribe, Apple Mail To Do, Sent, CNC/DMC, Serials, House, Notes/Playnet, Rocketbook, Netdata, Real Estate, Texas, Recipes, CNC, Swift, Save, Amazon
- Gmail account mailboxes include: Arrive - Shipments, Deleted Messages, Developer, Developer/Factor, Developer/Xcode, Drafts, Factor, Flagged by Guardio, Gamemonitor, Guardio - Malicious, HAM, HOA, Inbox, Junk, Notes, Playnet, Receipts, Sent Messages, Serials, Unroll.me, Unsunscribe, Woodworking, [Airmail], [Airmail]/Done, [Airmail]/Memo, [Airmail]/Send Later
- Both commands exited with code 0; total duration 1785ms; no errors
- Task ID: cron:4146a8cc1cca:be83e34c88484ea09a5752068fc87211

## Concepts
- himalaya email client
- mailbox enumeration
- IMAP folder listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
