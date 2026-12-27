---
type: CommandRun
title: Himalaya email read filtered for amounts and due dates
description: Read message 370099 from default account via himalaya CLI
resource: agentmemory://observation/obs_my21q5dk_5de7d14802ce
tags: ["himalaya CLI email client", "terminal command output parsing", "grep filtering", "电子邮件账单金额提取", "commandrun"]
timestamp: 2026-12-24T21:00:41.528251+00:00
source: agentmemory
session_id: local-faea4be38da0beedd795d7a61e278a510a7790a5061f1f6aca02aaef4cb53be7
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email client to read message 370099 from the default account, then filtered the HTML table output for lines containing "due", "amount", or dollar amounts. The extraction surfaced two bill amounts ($255.74 and $189.73) with associated due dates, indicating the command successfully parsed billing information from an email.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 370099 piped through grep -iE 'due|amount|\$[0-9] | head -20
- Output contained Amount: $255.74 and Due Date fields
- Output also contained a second Amount: $189.73 and Due Date field
- Exit code 0, no error, status ok, duration 1332 ms
- Task ID: cron:4146a8cc1cca:6416ece108fb4b2e9437954826652045

## Concepts
- himalaya CLI email client
- terminal command output parsing
- grep filtering
- 电子邮件账单金额提取

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
