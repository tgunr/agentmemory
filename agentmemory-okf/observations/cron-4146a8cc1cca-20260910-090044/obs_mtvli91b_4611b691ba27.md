---
type: CommandRun
title: List Himalaya email envelopes
description: Executing himalaya envelope list via terminal
resource: agentmemory://observation/obs_mtvli91b_4611b691ba27
tags: ["IMAP protocol", "CLI email client", "himalaya", "重设密码 (Reset password)", "commandrun"]
timestamp: 2026-09-10T14:01:12.759258+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260910_090044
importance: 2
confidence: 1
---
# Summary

The user queried the Himalaya CLI to list the most recent 50 email envelopes in the default account. The output shows several IMAP protocol warnings and a table of email metadata including ID, flags, subject, sender, and date.

## Facts
- Command used: himalaya envelope list --account default -s 50
- IMAP warnings detected regarding missing text and unsolicited status responses (HIGHESTMODSEQ)
- Displayed email IDs range from 112129 to 112161
- Contains multi-lingual subjects including Chinese ("重设密码或解锁 Apple 账户")

## Concepts
- IMAP protocol
- CLI email client
- himalaya
- 重设密码 (Reset password)

## Files
- `none`

_Importance: 2 · Confidence: 1_
