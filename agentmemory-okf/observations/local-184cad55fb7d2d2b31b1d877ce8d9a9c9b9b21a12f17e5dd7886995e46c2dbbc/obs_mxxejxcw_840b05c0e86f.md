---
type: CommandRun
title: Listed Gmail spam folder emails via himalaya CLI
description: Cron task enumerated 10 spam envelope headers
resource: agentmemory://observation/obs_mxxejxcw_840b05c0e86f
tags: ["himalaya email CLI", "Gmail spam folder", "email envelope listing", "commandrun"]
timestamp: 2026-12-21T15:00:55.328933+00:00
source: agentmemory
session_id: local-184cad55fb7d2d2b31b1d877ce8d9a9c9b9b21a12f17e5dd7886995e46c2dbbc
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to list envelope headers from the Gmail spam folder, returning 10 messages. The command completed successfully with exit code 0 and no errors. The output shows typical spam content including debt relief offers, fake receipts, DMARC reports, and promotional emails.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail -m '[Gmail]/Spam' -s 10
- Exit code 0, no error, duration 641ms
- 10 spam emails listed with IDs 52309-52318
- Senders include Google Cloud, National Debt Relief, DMARC reports, SpeedyLoan, AdultFriendFinder, Candy AI, Plex
- Email dates range from 2026-12-19 to 2026-12-21
- Task ID: cron:4146a8cc1cca:57d10675ab3e4314a1a1c4f273922e99

## Concepts
- himalaya email CLI
- Gmail spam folder
- email envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
