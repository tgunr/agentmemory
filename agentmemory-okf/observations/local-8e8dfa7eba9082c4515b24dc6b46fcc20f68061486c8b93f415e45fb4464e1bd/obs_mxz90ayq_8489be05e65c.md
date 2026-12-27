---
type: CommandRun
title: List himalaya mailboxes for default and gmail accounts
description: Terminal command listing email folders for two accounts
resource: agentmemory://observation/obs_mxz90ayq_8489be05e65c
tags: ["himalaya email client", "mailbox listing", "commandrun"]
timestamp: 2026-12-22T22:01:14.114373+00:00
source: agentmemory
session_id: local-8e8dfa7eba9082c4515b24dc6b46fcc20f68061486c8b93f415e45fb4464e1bd
importance: 2
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list mailboxes for two email accounts ("default" and "gmail"), displaying folder names for each. The output was truncated to 20 lines per account via head, and both commands succeeded with no errors, providing a snapshot of the email folder structure for both accounts.

## Facts
- Ran /opt/homebrew/bin/himalaya mailbox list for accounts "default" and "gmail", piping each through head -20
- Default account mailboxes: Sent Items, Lowes, Eufy, Archive, Coupons, DIY/Tools, Returnz, Eviction, HOA, Unsubscribe, Apple Mail To Do, Sent, CNC/DMC, Serials, House, Sent Messages
- Gmail account mailboxes: Arrive - Shipments, Deleted Messages, Developer, Developer/Factor, Developer/Xcode, Drafts, Factor, Flagged by Guardio, Gamemonitor, Guardio - Malicious, HAM, HOA, Inbox, Junk, Notes, Playnet
- Command completed successfully with exit code 0, no error; duration 1509ms

## Concepts
- himalaya email client
- mailbox listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
