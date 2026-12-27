---
type: CommandRun
title: Listed sent emails via himalaya (30 results)
description: terminal command on Sent mailbox, default account
resource: agentmemory://observation/obs_my2gq3ru_1eb87422e68c
tags: ["email management", "himalaya CLI", "sent mailbox listing", "commandrun"]
timestamp: 2026-12-25T04:00:33.690319+00:00
source: agentmemory
session_id: local-48d83b19bef60c38062dec5fcdf651d38a1f53965ef12a46fc39f4b24b5090f7
importance: 2
confidence: 1
---
# Summary

A himalaya CLI command listed the 30 most recent sent emails from the default account's Sent mailbox. The results include personal correspondence (Sheer, davec@mac.com), newsletters/automated mail, and unsubscribe-related messages. Output was truncated beyond the first ~10 rows.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default -m Sent -r --page-size 30
- Returned up to 30 sent email envelopes from account "default", Sent mailbox
- Message IDs range from 6344 down to 6335 in visible output
- Recipients include sheer@polymicro.net, frank@keesmail.com, vit-6577.1758659.7.U@news.conservativehq.com, multiple bounce/unsubscribe addresses, EA-8085.2762005.37.U@listen.americasvoice.news, and others
- Subjects include "Sheer", "Only davec@mac.com", "Bank Account", "Unsubscribe", and several blank/automated subjects
- Output was truncated (head -40 applied)

## Concepts
- email management
- himalaya CLI
- sent mailbox listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
