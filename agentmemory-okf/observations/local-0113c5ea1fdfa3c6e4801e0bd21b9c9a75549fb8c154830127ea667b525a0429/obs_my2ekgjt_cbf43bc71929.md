---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Ran himalaya envelope list for gmail account with page-size 20
resource: agentmemory://observation/obs_my2ekgjt_cbf43bc71929
tags: ["himalaya email CLI", "Gmail envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-25T03:00:11.081811+00:00
source: agentmemory
session_id: local-0113c5ea1fdfa3c6e4801e0bd21b9c9a75549fb8c154830127ea667b525a0429
importance: 3
confidence: 1
---
# Summary

The agent ran the himalaya CLI to list the most recent 20 Gmail envelopes. The command completed successfully in 810 ms, returning a formatted table showing email headers, flags, subjects, senders, dates, and sizes. Several messages are part of an ongoing "Hermes Agent" conversation from davec@mac.com.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 20 2&>1 | head -40
- Tool: terminal, duration: 810 ms, status: ok, no error
- Task ID: cron:4146a8cc1cca:b8be18f6a18a4641920a92c7001bfea8
- Output is a table of 20 email envelopes with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Multiple "Re: Hermes Agent" threads from davec@mac.com dated 2026-12-24
- Other senders include Ground News, Kilo, Quora Digest, MyMiniFactory, Plex, The Termly Team

## Concepts
- himalaya email CLI
- Gmail envelope listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
