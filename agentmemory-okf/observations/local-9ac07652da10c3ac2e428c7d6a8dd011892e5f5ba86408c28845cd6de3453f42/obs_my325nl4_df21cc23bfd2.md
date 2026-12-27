---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Cron task queried Gmail and filtered newsletter senders
resource: agentmemory://observation/obs_my325nl4_df21cc23bfd2
tags: ["himalaya CLI", "Gmail", "email filtering", "cron task", "commandrun"]
timestamp: 2026-12-25T14:00:31.144594+00:00
source: agentmemory
session_id: local-9ac07652da10c3ac2e428c7d6a8dd011892e5f5ba86408c28845cd6de3453f42
importance: 3
confidence: 1
---
# Summary

A terminal command queried the Gmail account using the himalaya CLI envelope list command, formatting results with awk and excluding known newsletter senders. The command completed successfully in 773ms and returned a filtered list of recent emails with flags, timestamps, and sizes.

## Facts
- Tool: terminal, command ran /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 100
- Status: ok, exit_code 0, duration 773 ms, task_id cron:4146a8cc1cca:5345ffcfa70c4931b724cef188dcbc1b
- Output listed emails from 2026-12-24 to 2026-12-25 with FLAGS, DATE, SIZE columns; some rows flagged with asterisk
- Filter excluded senders: davec@mac.com, Ground News, Kilo, MyMiniFactory, Plex, Termly, VEVOR, Nextdoor, Google AI Studio, Brilliant, Makera, Quora, Internxt
- Output limited to 40 lines via head -40 after awk field parsing and grep exclusion

## Concepts
- himalaya CLI
- Gmail
- email filtering
- cron task

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
