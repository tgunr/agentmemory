---
type: CommandRun
title: List himalaya email mailboxes for default and gmail accounts
description: Terminal command listing mailboxes via /opt/homebrew/bin/himalaya
resource: agentmemory://observation/obs_mxxywpr9_d4518b8dfd4c
tags: ["himalaya email client", "mailbox listing", "email account configuration", "commandrun"]
timestamp: 2026-12-22T00:30:44.325511+00:00
source: agentmemory
session_id: local-3e8b13d3a599455cbcf8f1d1d650ce3108a3554c50f36a5350cb8893af91f3dc
importance: 3
confidence: 1
---
# Summary

A terminal command listed mailboxes for two himalaya email accounts (default and gmail) using the /opt/homebrew/bin/himalaya binary. Both account listings completed successfully with exit code 0, revealing dozens of mailboxes across personal, work, and automated sources including folders from Airmail, Guardio, and various senders.

## Facts
- Command used himalaya with -a default and -a gmail flags to list mailboxes
- Default account mailboxes include: Sent Items, Lowes, Eufy, Archive, Coupons, DIY/Tools, Returnz, Eviction, HOA, Unsubscribe, Apple Mail To Do, Sent, CNC/DMC, Serials, House, Sent Messages, Notes/Playnet, Rocketbook, Netdata, Real Estate, Texas, Recipes, CNC, Swift, Save, Amazon
- Gmail account mailboxes include: Arrive - Shipments, Deleted Messages, Developer, Developer/Factor, Developer/Xcode, Drafts, Factor, Flagged by Guardio, Gamemonitor, Guardio - Malicious, HAM, HOA, Inbox, Junk, Notes, Playnet, Receipts, Sent Messages, Serials, Unroll.me, Unsunscribe, Woodworking, and [Airmail] subfolders
- Command exit code was 0 with no error; duration was 1570ms
- Tool call ID: call_6c1ad9af222a0dbb162f29e8; task ID: cron:4146a8cc1cca:88aa6dfe7c8f44f19be384a520a28705

## Concepts
- himalaya email client
- mailbox listing
- email account configuration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
