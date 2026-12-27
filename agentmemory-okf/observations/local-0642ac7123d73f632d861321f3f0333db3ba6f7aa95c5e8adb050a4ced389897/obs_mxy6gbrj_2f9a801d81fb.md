---
type: CommandRun
title: List himalaya email mailboxes
description: Enumerated mail folders for default account using himalaya CLI
resource: agentmemory://observation/obs_mxy6gbrj_2f9a801d81fb
tags: ["himalaya mailbox list", "email client CLI", "mail folder enumeration", "commandrun"]
timestamp: 2026-12-22T04:01:56.623276+00:00
source: agentmemory
session_id: local-0642ac7123d73f632d861321f3f0333db3ba6f7aa95c5e8adb050a4ced389897
importance: 3
confidence: 1
---
# Summary

A terminal command listed email mailboxes via the himalaya CLI for the default account. The command completed successfully with exit code 0 in 1117ms, returning roughly 35 folders including standard system mailboxes and custom project-specific folders.

## Facts
- Command: cd ~ && /opt/homebrew/bin/himalaya mailbox list --account default 2>&1 | sed -n '20,80p'
- Exit code: 0, no error
- Duration: 1117ms
- Task ID: cron:4146a8cc1cca:c9979828e46547079e747539d456ca59
- Mailboxes returned include Sent Messages, Inbox, Drafts, Junk, Deleted Messages, Starred, Flagged, Receipts, plus custom folders such as Woodworking, Rocketbook, LakeHouse, Xtool, Real Estate, Texas, Amazon

## Concepts
- himalaya mailbox list
- email client CLI
- mail folder enumeration

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
