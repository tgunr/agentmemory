---
type: CommandRun
title: Listed email envelopes from Junk and Spam folders via himalaya
description: Ran himalaya envelope list for default/Junk and gmail/[Gmail]/Spam accounts
resource: agentmemory://observation/obs_mxynjvtc_b3a8a5004b0a
tags: ["himalaya email CLI", "IMAP envelope listing", "junk/spam folder inspection", "メールクライアント", "commandrun"]
timestamp: 2026-12-22T12:00:36.048867+00:00
source: agentmemory
session_id: local-5d72cee371ae28a5387c773852053923b4ca3e2b8b55cc7351e9b728755fe668
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list recent email envelopes from the default account's Junk folder and the gmail account's [Gmail]/Spam folder. The Junk folder showed 10 messages with marketing and newsletter subjects; the Spam folder output was truncated. The operation succeeded without errors.

## Facts
- Tool: terminal; command used himalaya envelope list with --page-size 10 for two accounts
- Default/Junk folder returned 10 emails (IDs 267678-267687), all flagged with '*', dated 2026-12-21 to 2026-12-22
- Gmail/[Gmail]/Spam folder output was truncated after the header row
- Command completed successfully in 1911ms with no error
- One Junk email subject was in Japanese: 【重要】返金処理の確認をお願いいたします

## Concepts
- himalaya email CLI
- IMAP envelope listing
- junk/spam folder inspection
- メールクライアント

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
