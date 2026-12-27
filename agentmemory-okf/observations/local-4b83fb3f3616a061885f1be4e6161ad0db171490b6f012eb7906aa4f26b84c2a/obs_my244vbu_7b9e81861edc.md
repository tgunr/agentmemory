---
type: CommandRun
title: Himalaya email envelope search for 2026-12-24
description: Terminal command searched default account envelopes by date
resource: agentmemory://observation/obs_my244vbu_7b9e81861edc
tags: ["himalaya CLI", "email envelope search", "terminal command execution", "commandrun"]
timestamp: 2026-12-24T22:08:07.578411+00:00
source: agentmemory
session_id: local-4b83fb3f3616a061885f1be4e6161ad0db171490b6f012eb7906aa4f26b84c2a
importance: 3
confidence: 1
---
# Summary

A terminal command searched Himalaya email envelopes for the date 2026-12-24 using the default account with a page size of 200. The command completed successfully in 1564ms with exit code 0, returning 83 matching records. This indicates successful email metadata retrieval for the specified date.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default --page-size 200 'date 2026-12-24' 2&>1 | wc -l
- Output: 83 results
- Exit code: 0, error: null, duration: 1564ms
- Task ID: cron:4146a8cc1cca:5301d6380dd846fcb4ec4531041ac969
- Tool name: terminal, status: ok

## Concepts
- himalaya CLI
- email envelope search
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
