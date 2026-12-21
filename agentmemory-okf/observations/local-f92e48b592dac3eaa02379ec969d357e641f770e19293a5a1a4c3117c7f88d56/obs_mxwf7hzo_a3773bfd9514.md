---
type: CommandRun
title: himalaya envelope list for iCloud and Gmail accounts
description: Routine cron task checking 5 newest emails from default and gmail accounts via /opt/homebrew/bin/himalaya
resource: agentmemory://observation/obs_mxwf7hzo_a3773bfd9514
tags: ["himalaya email CLI", "envelope list", "cron task", "commandrun"]
timestamp: 2026-12-20T22:31:28.980665+00:00
source: agentmemory
session_id: local-f92e48b592dac3eaa02379ec969d357e641f770e19293a5a1a4c3117c7f88d56
importance: 3
confidence: 1
---
# Summary

A cron-triggered terminal command queried the five most recent email envelopes from two himalaya accounts (default/iCloud and gmail) and printed the current date. Both account listings completed successfully with no errors, displaying message IDs, flags, subjects, senders, dates, and sizes in table format.

## Facts
- Tool: terminal, duration: 2678 ms, exit_code: 0, no error
- Task ID: cron:4146a8cc1cca:056e297f4f5e4fa9b0778be83eb7f889
- Command ran at /tmp, used himalaya with --page-size 5 and sed -n '3,10p' for both accounts
- iCloud/default account showed 5 emails including Cron syncoid-runner jobs, IMDb sign-in, ROCKLER, and PwnCNC messages dated 2026-12-20
- Gmail account showed 5 flagged emails including Re: Hermes Agent threads from davec@mac.com, Quora Digest, and MyMiniFactory
- System date at completion: Sun Dec 20 16:31:28 CST 2026

## Concepts
- himalaya email CLI
- envelope list
- cron task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
