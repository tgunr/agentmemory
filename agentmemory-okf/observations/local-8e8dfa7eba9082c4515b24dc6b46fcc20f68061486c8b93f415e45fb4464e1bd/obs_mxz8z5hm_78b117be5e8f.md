---
type: Error
title: execute_code blocked in unattended cron session
description: Cron job attempted to run Python calling himalaya CLI for email enumeration
resource: agentmemory://observation/obs_mxz8z5hm_78b117be5e8f
tags: ["execute_code sandboxing", "cron unattended execution", "approvals.cron_mode", "himalaya email CLI", "error"]
timestamp: 2026-12-22T22:00:20.362789+00:00
source: agentmemory
session_id: local-8e8dfa7eba9082c4515b24dc6b46fcc20f68061486c8b93f415e45fb4464e1bd
importance: 5
confidence: 1
---
# Summary

The execute_code tool was blocked because it attempts to run arbitrary local Python, including subprocess calls, in an unattended cron session where no user can approve it. The blocked code intended to query the himalaya email CLI for two accounts and summarize recent inbox envelopes. No commands were executed; normal tools or an explicit cron approval mode are required instead.

## Facts
- Tool: execute_code, status: error, duration: 25 ms
- Block reason: arbitrary local Python/subprocess not allowed without user approval in cron; set approvals.cron_mode to approve if intentionally trusted
- Intended code: list email envelopes via /opt/homebrew/bin/himalaya for accounts "default" and "gmail" in INBOX, last 60 messages, JSON output
- Code would parse JSON and print date, sender, subject, flags, and message id for each envelope
- Task ID: cron:4146a8cc1cca:20d02b91cd674f25988246ce3cd0ce66

## Concepts
- execute_code sandboxing
- cron unattended execution
- approvals.cron_mode
- himalaya email CLI

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
