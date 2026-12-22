---
type: CommandRun
title: List junk email via himalaya CLI
description: Cron task queried iCloud and Gmail junk folders
resource: agentmemory://observation/obs_mxwouic5_c6d862ae5629
tags: ["himalaya email CLI", "IMAP mailbox namespace", "junk folder enumeration", "commandrun"]
timestamp: 2026-12-21T03:01:19.061036+00:00
source: agentmemory
session_id: local-1a20cfdb508ff7927aa463f3fde0293f588429596d616dff3d0589b2a4d946ea
importance: 3
confidence: 1
---
# Summary

A terminal command listed recent junk emails from two accounts. The iCloud default account returned 10 junk envelope rows, while the Gmail query failed because the [Gmail]/Junk mailbox is unknown on that IMAP server, suggesting a folder namespace mismatch. Despite the Gmail failure, the overall exit code was 0 due to piping through head.

## Facts
- Command ran in ~/.hermes/cache/scratch using /opt/homebrew/bin/himalaya envelope list
- iCloud default account Junk folder listed 10 emails successfully (IDs 267629-267638, subjects include $100 no deposit, MyChart Christmas Offer, Legacybox, Fabletics Scrubs)
- Gmail account failed: Error: IMAP SELECT failed: NO Unknown Mailbox: [Gmail]/Junk (Failure)
- Tool output exit_code was 0 despite the Gmail error (masked by pipe to head)
- Duration 1402 ms, task_id cron:4146a8cc1cca:00e58c0b058445b7ac32e853530e476e

## Concepts
- himalaya email CLI
- IMAP mailbox namespace
- junk folder enumeration

## Files
- `~/.hermes/cache/scratch`

_Importance: 3 · Confidence: 1_
