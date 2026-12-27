---
type: CommandRun
title: himalaya envelope list for Gmail pages 2-3
description: Terminal command listing email envelopes from Gmail account via himalaya CLI
resource: agentmemory://observation/obs_mxzxmjsc_114739eef9e5
tags: ["himalaya email client", "Gmail envelope list", "terminal command execution", "correo electrónico", "commandrun"]
timestamp: 2026-12-23T09:30:22.764976+00:00
source: agentmemory
session_id: local-2210934a8cd1dfa88628362acd5a31317ba52844e0aab50c2003c3234c95c77d
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to list envelope metadata for a Gmail account, iterating over pages 2 and 3 with 20 items per page. The command completed successfully with no errors, returning a formatted table of email headers including sender, subject, date, and size. This matters as it demonstrates email enumeration via the himalaya tool for subsequent processing or review.

## Facts
- Tool: terminal, command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 20 --page $p for pages 2 and 3
- Status: ok, no error, duration 1493ms, timeout 180s
- Task ID: cron:4146a8cc1cca:64b43af6741c48659877a248f446f5db
- Output is a table with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Sample senders include: Ground News, Trending on Nextdoor, davec@mac.com, Quora Digest, Alerts in Northridge, MyMiniFactory, The Termly Team
- Email dates observed around 2026-12-22, sizes ranging from 8 KiB to 99 KiB
- Message IDs range from at least 114911 to 114923 across the paginated output

## Concepts
- himalaya email client
- Gmail envelope list
- terminal command execution
- correo electrónico

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
