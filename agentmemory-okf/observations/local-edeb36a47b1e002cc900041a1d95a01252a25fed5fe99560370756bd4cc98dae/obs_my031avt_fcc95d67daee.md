---
type: CommandRun
title: SSH himalaya reads Gmail Important emails on mini.local
description: Cron task read 5 messages (IDs 41597, 41583, 41574, 41582, 41563) via himalaya CLI
resource: agentmemory://observation/obs_my031avt_fcc95d67daee
tags: ["SSH remote execution", "himalaya email CLI", "Gmail IMAP", "cron scheduled task", "commandrun"]
timestamp: 2026-12-23T12:01:49.145653+00:00
source: agentmemory
session_id: local-edeb36a47b1e002cc900041a1d95a01252a25fed5fe99560370756bd4cc98dae
importance: 3
confidence: 1
---
# Summary

A cron-triggered SSH command ran on mini.local to read five Gmail messages from the Important folder using the himalaya CLI. The retrieved emails included a Link verification message for RESOVANTIS MATERIALS LIMITED, a Kilo Code Stripe receipt for $19.00, and a Shopify billing notice for Carlton Crafted. The command completed successfully in 2,943 ms with no errors.

## Facts
- Command executed over SSH to mini.local: himalaya message read --account gmail -m "[Gmail]/Important" for message IDs 41597, 41583, 41574, 41582, 41563
- Message 41597: Link email verification from notifications@link.com for RESOVANTIS MATERIALS LIMITED, dated Dec 21, 2026
- Message 41583: Kilo Code receipt #2133-2168, $19.00 paid December 20, 2026 via Stripe (Kilo Pass Starter)
- Message 41574: Shopify Billing charge notice for Carlton Crafted dated December 19, 2026 (output truncated)
- Command succeeded: status ok, no error, duration 2943 ms, task_id cron:3ab5b1d9245e:4603b3aff5e742cb8fa191b00372567e

## Concepts
- SSH remote execution
- himalaya email CLI
- Gmail IMAP
- cron scheduled task

## Files
- `terminal`

_Importance: 3 · Confidence: 1_
