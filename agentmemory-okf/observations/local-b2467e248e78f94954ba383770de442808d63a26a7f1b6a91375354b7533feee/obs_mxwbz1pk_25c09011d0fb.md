---
type: CommandRun
title: Listed junk and spam emails via himalaya CLI
description: Routine email folder inspection for default Junk and Gmail Spam accounts
resource: agentmemory://observation/obs_mxwbz1pk_25c09011d0fb
tags: ["himalaya CLI", "email envelope listing", "junk/spam folder monitoring", "commandrun"]
timestamp: 2026-12-20T21:00:55.784302+00:00
source: agentmemory
session_id: local-b2467e248e78f94954ba383770de442808d63a26a7f1b6a91375354b7533feee
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to enumerate recent messages in two spam/junk folders. The default account's Junk folder and Gmail's [Gmail]/Spam folder were each queried for the 8 most recent envelopes, returning sender, subject, date, and size metadata. The operation succeeded and likely serves as a periodic mail hygiene check.

## Facts
- Ran `himalaya envelope list --account default -m Junk -s 8` to list 8 junk emails from default account
- Ran `himalaya envelope list --account gmail -m "[Gmail]/Spam" -s 8` to list 8 spam emails from Gmail account
- Default Junk subjects included neighbor noise alert, Prime Video payment update, Black Friday deal, Panera reopening
- Gmail Spam subjects included SpeedyLoan, AdultFriendFinder, DMARC report, Candy AI, Plex holiday movies
- Command completed successfully with status ok, duration 2089ms, no error
- Task ID: cron:4146a8cc1cca:69fa1393cb5c4d878e04e2ec2c3fddf9

## Concepts
- himalaya CLI
- email envelope listing
- junk/spam folder monitoring

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
