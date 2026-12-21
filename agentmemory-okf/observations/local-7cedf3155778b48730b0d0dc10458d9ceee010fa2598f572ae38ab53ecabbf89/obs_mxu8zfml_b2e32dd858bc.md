---
type: CommandRun
title: Listed junk email envelopes via himalaya CLI
description: Cron task checked default and gmail Junk mailboxes
resource: agentmemory://observation/obs_mxu8zfml_b2e32dd858bc
tags: ["himalaya email CLI", "junk mail envelope listing", "cron task", "commandrun"]
timestamp: 2026-12-19T10:01:42.621727+00:00
source: agentmemory
session_id: local-7cedf3155778b48730b0d0dc10458d9ceee010fa2598f572ae38ab53ecabbf89
importance: 2
confidence: 1
---
# Summary

A cron job executed a terminal command to enumerate junk email envelopes for two himalaya accounts. The default account's Junk mailbox contained 8 flagged messages from various senders, while the gmail account's Junk mailbox was empty. The command completed successfully with no errors.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --mailbox Junk --page-size 8 and same for gmail account
- Default account Junk: 8 emails listed (IDs 267517-267524), all flagged with *, dated 2026-12-18 to 2026-12-19
- Senders include Amazon.com, Maker Forums, ConservativeSense.com, ClearSight Health Report, History Facts, LinkedIn, EmmaClark
- Gmail Junk mailbox: empty (no rows returned)
- Exit code 0, is_error false, duration 2021ms

## Concepts
- himalaya email CLI
- junk mail envelope listing
- cron task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
