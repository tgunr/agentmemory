---
type: CommandRun
title: SSH to mini.local lists inbox emails via himalaya
description: Cron task executing himalaya envelope list on remote host
resource: agentmemory://observation/obs_my0378jz_07893db2fede
tags: ["SSH remote command execution", "himalaya email client", "cron job", "inbox envelope listing", "commandrun"]
timestamp: 2026-12-23T12:06:26.063213+00:00
source: agentmemory
session_id: local-edeb36a47b1e002cc900041a1d95a01252a25fed5fe99560370756bd4cc98dae
importance: 4
confidence: 1
---
# Summary

A cron-triggered terminal command SSHed into mini.local and ran himalaya to list envelope headers from the default account's Inbox. The command returned successfully, displaying 25 emails from December 22, 2026, including newsletters, shipping notifications, political updates, and automated cron job reports.

## Facts
- Executed: timeout 200 ssh -o BatchMode=yes mini.local 'himalaya envelope list --account default -m Inbox -p 2 -s 25 2&1'
- Command completed successfully in 2054ms with no error
- Retrieved page 2 of 25 emails from default account Inbox on mini.local
- Output includes email ID, flags, subject, sender, date, and size for messages dated 2026-12-22
- Task ID: cron:3ab5b1d9245e:4603b3aff5e742cb8fa191b00372567e

## Concepts
- SSH remote command execution
- himalaya email client
- cron job
- inbox envelope listing

_Importance: 4 · Confidence: 1_
