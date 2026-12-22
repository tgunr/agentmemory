---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Terminal command listing recent Gmail messages
resource: agentmemory://observation/obs_mxvrl2uo_6ddd37d4e5a7
tags: ["himalaya CLI", "Gmail", "command line email client", "envelope list", "commandrun"]
timestamp: 2026-12-20T11:30:11.758021+00:00
source: agentmemory
session_id: local-7ca57c73953c6b58f21d67547f46220af8d8a96244c504f717f57a923f294a25
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to list Gmail envelopes using the himalaya CLI client with a page size of 25. The output displays a table of recent emails dominated by a "Re: Hermes Agent" thread from davec@mac.com, alongside promotional and notification emails from services like Internxt, Ollama, Apple, and Ground News. The result was truncated in the tool output.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25 2&>1 | tail -40
- Output is an ASCII table with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Most recent emails are "Re: Hermes Agent" thread from davec@mac.com (IDs 114775-114794)
- Other senders include Internxt, Harvey Tools, Quora Digest, Ollama, Apple, Ground News
- Output was truncated after showing approximately 25 email rows

## Concepts
- himalaya CLI
- Gmail
- command line email client
- envelope list

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
