---
type: CommandRun
title: Listed junk/spam emails via himalaya CLI
description: Checked default/Junk, gmail/Junk, and gmail/Spam mailboxes
resource: agentmemory://observation/obs_mxz90gug_0dcf461be9d0
tags: ["himalaya email CLI", "IMAP mailbox listing", "junk/spam folder monitoring", "お手続き期限のご案内", "commandrun"]
timestamp: 2026-12-22T22:01:21.736704+00:00
source: agentmemory
session_id: local-8e8dfa7eba9082c4515b24dc6b46fcc20f68061486c8b93f415e45fb4464e1bd
importance: 4
confidence: 1
---
# Summary

A terminal command used himalaya to list recent junk/spam emails across three mailboxes. The default account's Junk folder contained 10 messages with subjects ranging from political newsletters to Japanese service notifications. The gmail Junk folder was empty, and the gmail Spam mailbox did not exist, producing an IMAP SELECT error. The overall command exited successfully despite the individual mailbox error.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default -m Junk -s 10; gmail/Junk; gmail/Spam
- default/Junk returned 10 emails, newest ID 267718 "STEALING STONES!!" from "Your Northridge neighbors"
- gmail/Junk mailbox was empty
- gmail/Spam failed: IMAP SELECT failed: NO Unknown Mailbox: Spam
- Tool call succeeded with exit_code 0, duration 3743ms, task_id cron:4146a8cc1cca:20d02b91cd674f25988246ce3cd0ce66
- Email subjects include Japanese text "お手続き期限のご案内" from SAISON カスタムサポート

## Concepts
- himalaya email CLI
- IMAP mailbox listing
- junk/spam folder monitoring
- お手続き期限のご案内

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
