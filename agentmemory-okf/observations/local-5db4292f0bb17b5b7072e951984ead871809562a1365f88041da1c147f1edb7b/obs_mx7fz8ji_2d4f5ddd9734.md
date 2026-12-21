---
type: CommandRun
title: Explored Apple Mail V10 directory structure
description: Terminal command listing MailData, account folder, and plist files
resource: agentmemory://observation/obs_mx7fz8ji_2d4f5ddd9734
tags: ["Apple Mail", "mbox", "plist", "SQLite", "Envelope Index", "mail data directory", "commandrun"]
timestamp: 2026-12-03T10:58:48.702877+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 3
confidence: 1
---
# Summary

A terminal command explored the local Apple Mail V10 storage layout to inventory mailbox data files. It listed the MailData support files, the contents of a specific account folder including mbox files, and located property list files across the directory tree. This matters for understanding where Apple Mail stores messages, rules, VIPs, and metadata on macOS.

## Facts
- Command executed: ls ~/Library/Mail/V10/MailData/, head of account directory C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F, and find for *.plist maxdepth 2
- Exit code 0, no error, duration 115 ms
- MailData contains Envelope Index SQLite files (Envelope Index, -shm, -wal), ExternalUpdates.storedata, and multiple plist files
- Account directory contains mbox folders: 3D.mbox, Amazon.mbox, Apple Mail To Do.mbox, Archive.mbox, CNC.mbox, CTC.mbox, Coupons .mbox, DIY.mbox, Deleted Messages.mbox, Drafts.mbox
- Found .mboxCache.plist files in multiple account directories under /Users/davec/Library/Mail/V10/
- Key plist files include VIPs.plist, RulesActiveState.plist, VIPMailboxes.plist, FlagMailboxes.plist, UnsyncedRules.plist, SmartMailboxesLocalProperties.plist
- User home directory is /Users/davec; Mail data lives in ~/Library/Mail/V10/

## Concepts
- Apple Mail
- mbox
- plist
- SQLite
- Envelope Index
- mail data directory

## Files
- `/Users/davec/Library/Mail/V10/MailData/`
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/`
- `/Users/davec/Library/Mail/V10/MailData/Envelope Index`
- `/Users/davec/Library/Mail/V10/MailData/VIPs.plist`
- `/Users/davec/Library/Mail/V10/MailData/RulesActiveState.plist`
- `/Users/davec/Library/Mail/V10/MailData/VIPMailboxes.plist`

_Importance: 3 · Confidence: 1_
