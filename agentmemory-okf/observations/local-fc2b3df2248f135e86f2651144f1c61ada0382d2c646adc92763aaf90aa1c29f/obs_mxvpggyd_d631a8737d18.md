---
type: CommandRun
title: Listed Junk folder emails via himalaya CLI
description: Ran himalaya envelope list on default account, Junk folder, 10 messages
resource: agentmemory://observation/obs_mxvpggyd_d631a8737d18
tags: ["himalaya email client", "CLI email envelope list", "Junk folder", "commandrun"]
timestamp: 2026-12-20T10:30:37.523121+00:00
source: agentmemory
session_id: local-fc2b3df2248f135e86f2651144f1c61ada0382d2c646adc92763aaf90aa1c29f
importance: 2
confidence: 1
---
# Summary

A terminal command successfully queried the himalaya email client to list 10 messages from the Junk folder of the default account. The output shows typical junk/spam emails from retail, news, and marketing senders, all flagged with '*', dated between December 19-20, 2026.

## Facts
- Command: himalaya envelope list --account default -m Junk -s 10 -w 200
- Exit code: 0, no errors
- 10 emails listed, IDs 267575-267584
- All emails marked with '*' flag
- Senders include Temu (3 emails), History Facts, SimplifyEm Account Services, Nerve Health Insider, Big-Pharma 122, The Beauty Science Desk, ConservativeSense.com, Your Northridge neighbors
- Date range: 2026-12-19 20:05 to 2026-12-20 09:18 UTC
- Message sizes range from 12.24 KiB to 120.07 KiB

## Concepts
- himalaya email client
- CLI email envelope list
- Junk folder

## Files
- `/tmp`

_Importance: 2 · Confidence: 1_
