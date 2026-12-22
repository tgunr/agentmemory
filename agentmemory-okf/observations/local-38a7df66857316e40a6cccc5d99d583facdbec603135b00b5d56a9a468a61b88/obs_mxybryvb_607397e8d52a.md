---
type: CommandRun
title: Himalaya CLI lists spam envelopes from default and Gmail accounts
description: Post-tool-call output from terminal execution of himalaya envelope list commands
resource: agentmemory://observation/obs_mxybryvb_607397e8d52a
tags: ["himalaya email CLI", "spam folder monitoring", "日本語 スパムメール", "commandrun"]
timestamp: 2026-12-22T06:30:57.863149+00:00
source: agentmemory
session_id: local-38a7df66857316e40a6cccc5d99d583facdbec603135b00b5d56a9a468a61b88
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to list the 10 most recent envelopes from the Junk folder of the default account and the [Gmail]/Spam folder of the Gmail account. Both commands succeeded, returning tabular email metadata including subjects, senders, dates, and sizes. Several subjects contain Japanese text, indicating multilingual spam/phishing content being monitored.

## Facts
- Tool: terminal, command ran /opt/homebrew/bin/himalaya envelope list --account default -s 10 -m Junk and --account gmail -s 10 -m '[Gmail]/Spam
- Status: ok, no error, duration 1630ms
- Task ID: cron:4146a8cc1cca:1ea317e05cab4a87ace5f0562377fc68
- Default Junk folder returned 10 emails including subjects in English and Japanese (e.g., 【重要】返金処理の確認をお願いいたします, 口座振替のご登録が未完了です｜お支払い手続きのお願い)
- Gmail Spam folder output began with holiday-themed email, truncated after header
- Output columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE

## Concepts
- himalaya email CLI
- spam folder monitoring
- 日本語 スパムメール

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
