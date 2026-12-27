---
type: CommandRun
title: Remote himalaya email envelope listing via SSH
description: Cron task cron:3ab5b1d9245e:4603b3aff5e742cb8fa191b00372567e polled two mailboxes on mini.local
resource: agentmemory://observation/obs_my031hue_a71b3358fb8c
tags: ["himalaya email CLI", "IMAP envelope listing", "SSH remote command execution", "cron scheduled task", "commandrun"]
timestamp: 2026-12-23T12:01:58.166821+00:00
source: agentmemory
session_id: local-edeb36a47b1e002cc900041a1d95a01252a25fed5fe99560370756bd4cc98dae
importance: 4
confidence: 1
---
# Summary

A cron-triggered SSH command ran himalaya on mini.local to list recent envelopes from Gmail's Important folder (page 2) and the default account's Flagged folder. Both queries succeeded, returning message IDs, flags, subjects, senders, dates, and sizes without errors.

## Facts
- Command: timeout 120 ssh -o BatchMode=yes mini.local 'himalaya envelope list --account gmail -m "[Gmail]/Important" -p 2 -s 25; himalaya envelope list --account default -m Flagged -s 10'
- Gmail [Gmail]/Important page 2: 8 messages from davec@mac.com dated 2026-12-16, subjects include Bank Account and Re: Hermes Agent
- Default account Flagged folder: 14 flagged messages from 2017-2022, senders include Blaster Suite, Integrity Home, MacHeist, PayPal, eBay, Snapmaker US
- Exit code 0, no error, duration 3001ms
- Task ID: cron:3ab5b1d9245e:4603b3aff5e742cb8fa191b00372567e, tool_call_id: call_06c233de8c4dbcff0040740f

## Concepts
- himalaya email CLI
- IMAP envelope listing
- SSH remote command execution
- cron scheduled task

## Files
- `mini.local`

_Importance: 4 · Confidence: 1_
