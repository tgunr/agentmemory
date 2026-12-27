---
type: CommandRun
title: himalaya email search for "deadline" across two accounts
description: Ran terminal command searching email bodies via himalaya CLI on default and gmail accounts
resource: agentmemory://observation/obs_my40g9tc_f15907ca4b71
tags: ["himalaya email CLI", "email envelope search", "terminal command execution", "commandrun"]
timestamp: 2026-12-26T06:00:33.456545+00:00
source: agentmemory
session_id: local-3f3c00f57143fcc65794348ee5c91f1d2edb6d0269e0ab5d6b56de1d6c56c20c
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to search email bodies containing "deadline" across two himalaya accounts (default and gmail). The default account surfaced marketing and notification emails from mid-to-late December 2026, while the gmail account showed a thread of "Re: Hermes Agent" messages from davec@mac.com on December 25, 2026. The command completed successfully in 1851ms.

## Facts
- Tool: terminal, duration: 1851ms, status: ok, no error
- Command searched himalaya envelope search --account default "body deadline" and --account gmail "body deadline", limited to 25 results each
- Default account returned 10 emails including subjects about holiday deals, vet alerts, gardening seeds (dates 2026-12-13 to 2026-12-23)
- Gmail account returned multiple "Re: Hermes Agent" emails from davec@mac.com dated 2026-12-25
- Task ID: cron:4146a8cc1cca:585f2e192d0f4a4bb6eebe12b92f357f, tool_call_id: call_7a4746ac71c561a5959063be

## Concepts
- himalaya email CLI
- email envelope search
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
