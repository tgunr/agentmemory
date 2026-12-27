---
type: CommandRun
title: List Junk emails via himalaya CLI
description: Ran himalaya envelope list for default and gmail Junk mailboxes
resource: agentmemory://observation/obs_my3jba7s_3b4c30f440f8
tags: ["himalaya CLI email client", "IMAP junk folder enumeration", "commandrun"]
timestamp: 2026-12-25T22:00:47.224149+00:00
source: agentmemory
session_id: local-231caf26d57259cc567a5389afddb309356298a42ef6148c8b11962e6682ba46
importance: 2
confidence: 1
---
# Summary

The terminal ran himalaya to enumerate Junk folder envelopes for two email accounts. The default account returned 8 messages from Dec 25, 2026, while the Gmail Junk folder was empty, confirming the CLI mail client can query both accounts.

## Facts
- Executed himalaya envelope list for account default mailbox Junk with page-size 8
- Default account Junk folder contains 8 emails dated 2026-12-25
- Gmail Junk mailbox returned zero messages
- Command completed successfully with exit code 0 and no error

## Concepts
- himalaya CLI email client
- IMAP junk folder enumeration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
