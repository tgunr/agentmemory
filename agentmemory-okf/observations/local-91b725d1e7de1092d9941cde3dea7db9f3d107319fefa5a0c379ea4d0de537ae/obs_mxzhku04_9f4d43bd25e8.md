---
type: CommandRun
title: Himalaya lists empty Gmail Junk mailbox
description: Terminal command checked Gmail Junk folder and found no messages
resource: agentmemory://observation/obs_mxzhku04_9f4d43bd25e8
tags: ["email CLI", "Himalaya", "Gmail Junk folder", "commandrun"]
timestamp: 2026-12-23T02:01:08.836759+00:00
source: agentmemory
session_id: local-91b725d1e7de1092d9941cde3dea7db9f3d107319fefa5a0c379ea4d0de537ae
importance: 3
confidence: 1
---
# Summary

The Himalaya email CLI was invoked via terminal to list envelopes in the Gmail Junk mailbox. The command succeeded but returned an empty result set, confirming zero messages in the Junk folder.

## Facts
- Executed: /opt/homebrew/bin/himalaya envelope list --account gmail --mailbox Junk --page-size 15
- Exit code: 0, status: ok, duration: 710ms
- Result: empty table with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- No emails present in Gmail Junk mailbox

## Concepts
- email CLI
- Himalaya
- Gmail Junk folder

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
