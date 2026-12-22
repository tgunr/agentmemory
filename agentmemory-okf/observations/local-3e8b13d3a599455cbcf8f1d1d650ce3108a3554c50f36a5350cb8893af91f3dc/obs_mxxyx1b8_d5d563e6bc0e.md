---
type: CommandRun
title: himalaya envelope list across default and gmail accounts
description: Cron task cron:4146a8cc1cca:88aa6dfe7c8f44f19be384a520a28705, duration 9156ms, status ok
resource: agentmemory://observation/obs_mxxyx1b8_d5d563e6bc0e
tags: ["himalaya CLI", "IMAP mailbox enumeration", "email spam folder inspection", "cron task", "commandrun"]
timestamp: 2026-12-22T00:30:59.300749+00:00
source: agentmemory
session_id: local-3e8b13d3a599455cbcf8f1d1d650ce3108a3554c50f36a5350cb8893af91f3dc
importance: 4
confidence: 1
---
# Summary

A cron-triggered terminal command enumerated recent email headers from two himalaya accounts across common spam/junk folders. The default account's Junk folder contained 12 recent messages, while its Spam and [Gmail]/Spam mailboxes do not exist. The gmail account's Junk was empty, and its [Gmail]/Spam folder had content that was truncated in the output.

## Facts
- Ran himalaya CLI (-a default and -a gmail) listing envelopes for folders: Junk, Spam, "[Gmail]/Spam", "Junk Email", page size 12, width 150
- default:Junk returned 12 emails (IDs 267680-267669), subjects include Willis Supermarket ad, Japanese refund request, Last Call, TikTok, Montgomery sales, Saison Card, wellness peptides, History Facts, neighbors, Legacybox tapes, Chaturbate alert, Nextdoor
- default:Spam and default:[Gmail]/Spam failed with "IMAP SELECT failed: NO Mailbox does not exist"
- gmail:Junk returned empty; gmail:[Gmail]/Spam returned emails (output truncated)
- Tool: terminal, task_id: cron:4146a8cc1cca:88aa6dfe7c8f44f19be384a520a28705, no error

## Concepts
- himalaya CLI
- IMAP mailbox enumeration
- email spam folder inspection
- cron task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
