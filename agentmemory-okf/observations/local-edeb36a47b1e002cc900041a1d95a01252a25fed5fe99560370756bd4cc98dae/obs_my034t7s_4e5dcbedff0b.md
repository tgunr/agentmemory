---
type: CommandRun
title: SSH Gmail search via himalaya found Plex sign-in emails
description: Ran on mini.local via cron task cron:3ab5b1d9245e
resource: agentmemory://observation/obs_my034t7s_4e5dcbedff0b
tags: ["himalaya email search", "Gmail IMAP search", "SSH remote command execution", "cron scheduled task", "Plex sign-in notification", "commandrun"]
timestamp: 2026-12-23T12:04:32.872293+00:00
source: agentmemory
session_id: local-edeb36a47b1e002cc900041a1d95a01252a25fed5fe99560370756bd4cc98dae
importance: 3
confidence: 1
---
# Summary

A scheduled cron task executed an SSH command to mini.local that used himalaya to search Gmail for payment, billing, and Plex emails after specific dates. No payments or billing emails were found, but two Plex "New sign-in" notifications from 2026-12-22 were retrieved, indicating recent account access activity.

## Facts
- Command: timeout 200 ssh -o BatchMode=yes mini.local running himalaya envelope search against gmail account, mailbox [Gmail]/All Mail
- Searched for emails after 2026-12-21 from payments-noreply@google.com and billing-noreply@google.com; both returned empty result sets
- Searched for emails after 2026-12-20 from plex.tv; found 2 messages: IDs 175486 and 175451, both "New sign-in to your Plex account" from Plex
- Plex email dates: 2026-12-22 22:43+00:00 (16.84 KiB) and 2026-12-22 14:06+00:00 (16.84 KiB)
- Command exit code: 0, duration: 4444ms, status: ok, no error

## Concepts
- himalaya email search
- Gmail IMAP search
- SSH remote command execution
- cron scheduled task
- Plex sign-in notification

## Files
- `mini.local`

_Importance: 3 · Confidence: 1_
