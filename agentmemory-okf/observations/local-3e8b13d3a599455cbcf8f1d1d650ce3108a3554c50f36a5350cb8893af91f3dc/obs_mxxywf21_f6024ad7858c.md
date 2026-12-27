---
type: CommandRun
title: himalaya CLI lists INBOX email envelopes
description: Terminal command run via post_tool_call hook
resource: agentmemory://observation/obs_mxxywf21_f6024ad7858c
tags: ["himalaya email CLI", "email envelope listing", "cron job monitoring", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T00:30:30.457228+00:00
source: agentmemory
session_id: local-3e8b13d3a599455cbcf8f1d1d650ce3108a3554c50f36a5350cb8893af91f3dc
importance: 3
confidence: 1
---
# Summary

A terminal command executed the himalaya email CLI to list the 45 most recent INBOX message envelopes. The command completed successfully in 1777 ms, returning a table of email IDs, flags, subjects, senders, dates, and sizes. This is a routine email enumeration with no files modified.

## Facts
- Command: cd ~ && /opt/homebrew/bin/himalaya -a default envelope list -m INBOX -s 45 -w 160 2&>1 | head -55
- Tool: terminal, duration 1777 ms, status ok, no error
- Task ID: cron:4146a8cc1cca:88aa6dfe7c8f44f19be384a520a28705
- Tool call ID: call_bcad23365e802278d1a09f90
- Listed 45 most recent INBOX envelopes including subjects from Houston Chronicle, Amazon, FedEx, Aikido Security, and cron syncoid-runner alerts

## Concepts
- himalaya email CLI
- email envelope listing
- cron job monitoring
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
