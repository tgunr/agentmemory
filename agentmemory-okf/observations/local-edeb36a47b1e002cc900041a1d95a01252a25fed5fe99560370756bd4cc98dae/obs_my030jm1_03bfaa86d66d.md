---
type: CommandRun
title: List himalaya accounts and Gmail mailboxes
description: Routine email account/mailbox inventory via SSH to mini.local
resource: agentmemory://observation/obs_my030jm1_03bfaa86d66d
tags: ["himalaya CLI", "email triage", "Gmail IMAP labels", "commandrun"]
timestamp: 2026-12-23T12:01:13.801134+00:00
source: agentmemory
session_id: local-edeb36a47b1e002cc900041a1d95a01252a25fed5fe99560370756bd4cc98dae
importance: 2
confidence: 1
---
# Summary

A cron-triggered SSH command enumerated the configured himalaya email accounts and the full mailbox folder list for the gmail account. The gmail account exposes a large set of custom labels/folders, indicating an active inbox with many categorized streams. This inventory likely supports a subsequent email triage or processing step.

## Facts
- Two himalaya accounts configured: "default" (imap, smtp, default) and "gmail" (imap, smtp)
- Gmail mailbox listing returned ~39 mailboxes including Inbox, Drafts, Sent Messages, Deleted Messages, Junk, Spam, Trash, Starred, Important, All Mail
- Custom Gmail labels present: Arrive - Shipments, Developer, Developer/Factor, Developer/Xcode, Factor, Flagged by Guardio, Gamemonitor, Guardio - Malicious, HAM, HOA, Notes, Playnet, Receipts, Serials, Unroll.me, Unsunscribe, Woodworking, plus [Airmail] subfolders
- Command exited successfully (exit code 0, no error)

## Concepts
- himalaya CLI
- email triage
- Gmail IMAP labels

_Importance: 2 · Confidence: 1_
