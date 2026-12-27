---
type: CommandRun
title: Listed Himalaya mailboxes for default and gmail accounts
description: Terminal command ran himalaya mailbox list for two accounts, exit code 0
resource: agentmemory://observation/obs_mxzhkkpv_b180be93f163
tags: ["himalaya email client", "mailbox listing", "cuenta de correo", "commandrun"]
timestamp: 2026-12-23T02:00:56.803226+00:00
source: agentmemory
session_id: local-91b725d1e7de1092d9941cde3dea7db9f3d107319fefa5a0c379ea4d0de537ae
importance: 2
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to list mailbox folders for the "default" and "gmail" accounts. Both commands succeeded, revealing folder structures for two separate email configurations, useful for understanding the email account setup in this environment.

## Facts
- Command: /opt/homebrew/bin/himalaya mailbox list --account default and --account gmail
- Default account mailboxes include: Sent Items, Lowes, Eufy, Archive, Coupons, DIY/Tools, Returnz, Eviction, HOA, Unsubscribe, Apple Mail To Do, Sent, CNC/DMC, Serials, House, Sent Messages
- Gmail account mailboxes include: Inbox, Drafts, Sent Messages, Junk, Notes, Developer, Developer/Factor, Developer/Xcode, HAM, HOA, Receipts, Serials, Unroll.me, Unsunscribe, and others
- Command duration: 1777ms, exit code 0, no error

## Concepts
- himalaya email client
- mailbox listing
- cuenta de correo

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
