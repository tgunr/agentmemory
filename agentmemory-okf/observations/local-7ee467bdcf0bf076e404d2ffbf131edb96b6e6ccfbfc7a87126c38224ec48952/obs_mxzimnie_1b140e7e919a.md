---
type: CommandRun
title: himalaya email search fails with invalid 'unseen' query
description: Terminal command searched unseen emails on default and gmail accounts
resource: agentmemory://observation/obs_mxzimnie_1b140e7e919a
tags: ["himalaya email CLI", "email search query syntax", "terminal command execution", "commandrun"]
timestamp: 2026-12-23T02:30:33.350698+00:00
source: agentmemory
session_id: local-7ee467bdcf0bf076e404d2ffbf131edb96b6e6ccfbfc7a87126c38224ec48952
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to search for unseen emails using himalaya on two accounts (default and gmail). The search query `unseen` is not supported by himalaya's envelope search parser, which expects operators like from, subject, flag, or date-based filters. The command completed without a tool error, revealing the correct query syntax for future email searches.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default unseen and --account gmail unseen
- himalaya rejected `unseen` as a search query; valid operators: not, date, after, from, to, subject, body, flag, nested filter
- Both account searches returned the same parse error; tool exit code was 0 due to pipeline
- Task ID: cron:4146a8cc1cca:27472817b2904ac682ee8a49b8e1fe2b; duration 1495ms

## Concepts
- himalaya email CLI
- email search query syntax
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
