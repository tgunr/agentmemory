---
type: file_write
title: Wrote mini-reminders.py SSH helper client script
description: Tool call call_51ef9292cf7686ecd33eed4d completed in 6061ms with status ok
resource: agentmemory://observation/obs_mxu5clln_3890a7fdf154
tags: ["SSH automation", "Apple Reminders integration", "inter-machine scripting", "file_write"]
timestamp: 2026-12-19T08:19:58.427078+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

A Python CLI script was written that talks to Apple Reminders on mini.local from pve.local. Since pve has no EventKit, all operations go through a single signed helper app on mini via SSH, sending base64-encoded JSON requests and reading JSON responses. The script implements list, read, and create operations with proper error handling and exit codes.

## Facts
- Script written to /home/davec/.hermes/scripts/mi (path truncated in output)
- SSH_HOST is mini.local; APP is a signed RK Reminders Helper.app under a hash-named cache directory on Mini
- Supports three subcommands: lists, read (--list repeatable), create (--list, --title, --notes, --due, --time, --tz)
- Each operation is one SSH round-trip using BatchMode=yes and ConnectTimeout=10; request/response passed via base64-encoded JSON in temp files
- Helper timeout is 60 seconds (120 polls at 0.5s); script exits 1 when answer.ok is false
- Create command builds a due date object with year/month/day/calendar=gregorian, optionally hour/minute/timeZone when --time is provided

## Concepts
- SSH automation
- Apple Reminders integration
- inter-machine scripting

## Files
- `/home/davec/.hermes/scripts/mi`

_Importance: 5 · Confidence: 1_
