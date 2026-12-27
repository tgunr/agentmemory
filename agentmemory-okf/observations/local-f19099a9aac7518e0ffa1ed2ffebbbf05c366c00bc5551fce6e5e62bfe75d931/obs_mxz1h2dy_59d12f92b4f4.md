---
type: CommandRun
title: List Gmail email envelopes via himalaya CLI
description: Ran himalaya envelope list for gmail account with page size 60
resource: agentmemory://observation/obs_mxz1h2dy_59d12f92b4f4
tags: ["himalaya email CLI", "Gmail envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T18:30:19.222893+00:00
source: agentmemory
session_id: local-f19099a9aac7518e0ffa1ed2ffebbbf05c366c00bc5551fce6e5e62bfe75d931
importance: 2
confidence: 1
---
# Summary

A terminal command was executed to list the most recent 60 email envelopes from a Gmail account using the himalaya CLI email client. The command completed successfully in 853ms and returned a table of message IDs, subjects, senders, timestamps, and sizes, dominated by automated and notification emails from that date.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 60 2&>1 | tail -60
- Tool: terminal, duration 853ms, status ok, no error
- Task ID: cron:4146a8cc1cca:b65c7f8a665946fb9eae827db5286cd0
- Output shows recent emails dated 2026-12-22, including Hermes Agent replies, Plex sign-in alert, Makera CNC builds, Quora digests, and Shapr3D terms update
- Visible email IDs range from 114886 to 114910

## Concepts
- himalaya email CLI
- Gmail envelope listing
- terminal command execution

_Importance: 2 · Confidence: 1_
