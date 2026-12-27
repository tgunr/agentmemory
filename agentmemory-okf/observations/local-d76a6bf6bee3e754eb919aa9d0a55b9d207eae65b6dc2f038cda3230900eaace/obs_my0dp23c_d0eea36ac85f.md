---
type: CommandRun
title: Himalaya email envelope list for default and gmail accounts
description: post_tool_call hook, terminal command executed successfully
resource: agentmemory://observation/obs_my0dp23c_d0eea36ac85f
tags: ["himalaya email CLI", "envelope list", "terminal command execution", "commandrun"]
timestamp: 2026-12-23T17:00:13.656958+00:00
source: agentmemory
session_id: local-d76a6bf6bee3e754eb919aa9d0a55b9d207eae65b6dc2f038cda3230900eaace
importance: 3
confidence: 1
---
# Summary

A terminal command queried the himalaya email CLI for envelope listings from the default and gmail accounts. The default account returned 25 recent emails dated December 23, 2026, with subjects ranging from newsletters to promotions. The command completed successfully in 1822ms with no errors.

## Facts
- Tool: terminal, command ran /opt/homebrew/bin/himalaya envelope list for accounts default and gmail with page-size 25
- Command executed from home directory, output piped through head -60 for each account
- Status: ok, is_error: false, duration_ms: 1822, task_id: cron:4146a8cc1cca:c9b76e98178944b39b106753c8233b81
- Default account listing shows 25 email envelopes with IDs 370076 down to 370059, dated 2026-12-23
- Gmail account section header present but its output was truncated in the captured result
- Email fields displayed: ID, FLAGS, SUBJECT, FROM, DATE, SIZE

## Concepts
- himalaya email CLI
- envelope list
- terminal command execution

_Importance: 3 · Confidence: 1_
