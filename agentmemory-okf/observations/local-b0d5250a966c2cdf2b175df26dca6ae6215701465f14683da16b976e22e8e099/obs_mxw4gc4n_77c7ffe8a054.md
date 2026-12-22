---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Ran himalaya envelope list --account gmail --page-size 45
resource: agentmemory://observation/obs_mxw4gc4n_77c7ffe8a054
tags: ["himalaya email CLI", "Gmail envelope list", "command-line email client", "commandrun"]
timestamp: 2026-12-20T17:30:25.511404+00:00
source: agentmemory
session_id: local-b0d5250a966c2cdf2b175df26dca6ae6215701465f14683da16b976e22e8e099
importance: 4
confidence: 1
---
# Summary

Executed a terminal command to list Gmail email envelopes using the himalaya CLI client. The command succeeded in 784ms and returned a formatted table of recent emails with metadata such as sender, subject, date, and size. This demonstrates email retrieval via a command-line interface for the Gmail account.

## Facts
- Command: cd ~; /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 45 2&>1 | head -60
- Tool: terminal, duration: 784ms, status: ok, no error
- Task ID: cron:4146a8cc1cca:b57c760355074883adfd4e4d996eda90
- Output rendered as a table with ID, FLAGS, SUBJECT, FROM, DATE, SIZE columns
- Recent emails from Nextdoor, davec@mac.com (Hermes Agent), History, Quora, Microsoft Rewards, VoIP.ms
- himalaya binary located at /opt/homebrew/bin/himalaya

## Concepts
- himalaya email CLI
- Gmail envelope list
- command-line email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
