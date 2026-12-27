---
type: CommandRun
title: List Gmail envelopes via Himalaya CLI
description: Ran himalaya envelope list --account gmail --page-size 25
resource: agentmemory://observation/obs_my2gpnia_de752f1aead1
tags: ["Himalaya CLI email client", "Gmail envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-25T04:00:12.610772+00:00
source: agentmemory
session_id: local-48d83b19bef60c38062dec5fcdf651d38a1f53965ef12a46fc39f4b24b5090f7
importance: 3
confidence: 1
---
# Summary

The terminal ran the Himalaya CLI to list Gmail email envelopes. The command succeeded in 805ms, returning a paginated table of 25 emails with metadata including IDs, flags, subjects, senders, dates, and sizes. Many messages are replies about "Hermes Agent" from davec@mac.com.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25 2&>1 | head -60
- Status: ok, duration_ms: 805, is_error: false
- Task ID: cron:4146a8cc1cca:3f0603fd1bcf4a16a70b473de1f35e35
- Output is a table with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE listing 25 emails
- Multiple emails from davec@mac.com with subject "Re: Hermes Agent"

## Concepts
- Himalaya CLI email client
- Gmail envelope listing
- terminal command execution

_Importance: 3 · Confidence: 1_
