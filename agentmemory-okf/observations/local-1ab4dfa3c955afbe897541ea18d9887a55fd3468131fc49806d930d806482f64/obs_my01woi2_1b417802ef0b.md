---
type: CommandRun
title: Listed Gmail envelopes via himalaya CLI
description: Ran himalaya envelope list --account gmail -s 20 | tail -40
resource: agentmemory://observation/obs_my01woi2_1b417802ef0b
tags: ["himalaya email CLI", "Gmail envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-23T11:30:13.898112+00:00
source: agentmemory
session_id: local-1ab4dfa3c955afbe897541ea18d9887a55fd3468131fc49806d930d806482f64
importance: 4
confidence: 1
---
# Summary

A terminal command listed the 20 most recent Gmail email envelopes using the himalaya CLI client, piped through tail -40. The command completed successfully in 780ms and returned a formatted table of message IDs, flags, subjects, senders, dates, and sizes, dominated by Re: Hermes Agent threads from davec@mac.com alongside newsletters and security alerts. This captures recent inbox activity for context or email-processing automation.

## Facts
- Tool: terminal; command: /opt/homebrew/bin/himalaya envelope list --account gmail -s 20 2&>1 | tail -40
- Status: ok; duration: 780ms; task_id: cron:4146a8cc1cca:c4873a13e08f4185988deba509cd9cc9
- Output is a table of recent Gmail envelopes with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Visible message IDs range from 114927 to 114946; output truncated after 40 lines
- Senders include davec@mac.com (multiple Re: Hermes Agent replies), Internxt, Harvey Tools, Quora Digest, TurnKey GNU/Linux, Ground News
- Several messages carry the asterisk flag (*), including IDs 114946, 114942, 114941, 114935, 114933, 114929

## Concepts
- himalaya email CLI
- Gmail envelope listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
