---
type: CommandRun
title: Listed Apple Mail V10 directory structure and mailboxes
description: Terminal command explored ~/Library/Mail/V10/ for user davec
resource: agentmemory://observation/obs_mxy6evsd_3c15054080c9
tags: ["Apple Mail", "mbox", "MailData", "macOS Mail.app", "メールボックス", "commandrun"]
timestamp: 2026-12-22T04:00:49.261320+00:00
source: agentmemory
session_id: local-0642ac7123d73f632d861321f3f0333db3ba6f7aa95c5e8adb050a4ced389897
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to explore the macOS Apple Mail V10 storage structure. It revealed multiple email account directories under ~/Library/Mail/V10/, each containing various .mbox folders including standard system mailboxes (INBOX, Drafts, Sent, Junk, Deleted Messages) and numerous custom folders. The MailData directory contains SQLite envelope indexes, plist configuration files, and iCloud sync data. This matters for understanding local email storage layout and potential mail extraction or analysis.

## Facts
- Command: ls ~/Library/Mail/V10/MailData/ | head; for d in ~/Library/Mail/V10/*/; do echo "== $d"; ls "$d" | head -20; done
- Exit code: 0, status: ok, duration: 142ms
- MailData contains: BiomeStream, DefaultCounts, Envelope Index, Envelope Index-shm, Envelope Index-wal, ExternalUpdates.storedata, FlagMailboxes.plist, RulesActiveState.plist, Signatures, and various EMUbiquitouslyPersistedDictionary plist files
- Four account directories found: 30012714-CFA4-4EDA-8F29-6F30C6EA5717, 5C7C2487-79E5-4187-8B9E-45F2474ACD4A, 93D09F21-7DC2-4FF3-9332-2C4AE2EE6F54, C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F
- Mailbox folders include INBOX.mbox, Deleted Messages.mbox, Drafts.mbox, Sent Messages.mbox, Junk.mbox, and many custom mbox folders (Government, Amazon, HAM, HOA, Woodworking, Receipts, etc.)

## Concepts
- Apple Mail
- mbox
- MailData
- macOS Mail.app
- メールボックス

## Files
- `~/Library/Mail/V10/MailData/`
- `~/Library/Mail/V10/30012714-CFA4-4EDA-8F29-6F30C6EA5717/`
- `~/Library/Mail/V10/5C7C2487-79E5-4187-8B9E-45F2474ACD4A/`
- `~/Library/Mail/V10/93D09F21-7DC2-4FF3-9332-2C4AE2EE6F54/`
- `~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/`

_Importance: 5 · Confidence: 1_
