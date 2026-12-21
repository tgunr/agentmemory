---
type: CommandRun
title: Count unread emails across himalaya accounts
description: Terminal command checked default and gmail accounts for unread messages
resource: agentmemory://observation/obs_mxwr0b6q_bf978ed4f2cf
tags: ["himalaya email CLI", "unread email search", "terminal command", "commandrun"]
timestamp: 2026-12-21T04:01:48.962124+00:00
source: agentmemory
session_id: local-9ced39f7d86bdb1f7acf1468568a02e957b521066c7a1f467e8adb45320b0e0f
importance: 2
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to search for unread emails across two accounts (default and gmail), reporting 4 unread messages in each. The command completed successfully with exit code 0 in 1170ms.

## Facts
- Ran himalaya --account default and --account gmail envelope search --page-size 40 "unread"
- Piped output through grep -c "│" to count unread email rows
- default account: 4 unread emails; gmail account: 4 unread emails
- Command executed in /tmp, exit code 0, duration 1170ms, no errors
- Task ID: cron:4146a8cc1cca:6d01773d43b74f69bec7eb1fce17e71a

## Concepts
- himalaya email CLI
- unread email search
- terminal command

_Importance: 2 · Confidence: 1_
