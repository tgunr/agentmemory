---
type: CommandRun
title: Himalaya CLI email search for 2026-12-21
description: Ran himalaya envelope search to list emails dated December 21, 2026
resource: agentmemory://observation/obs_mxy49932_cd2921a1ec4f
tags: ["himalaya email CLI", "envelope search", "commandrun"]
timestamp: 2026-12-22T03:00:27.326584+00:00
source: agentmemory
session_id: local-e911e505570835a5788f0e2505c08176e244c8d75080271f48a9fd51287bbd47
importance: 3
confidence: 1
---
# Summary

A terminal command searched the default himalaya email account for messages dated 2026-12-21, returning a formatted table of emails with subjects, senders, timestamps, and sizes. The command completed successfully with no errors.

## Facts
- Command: cd ~; /opt/homebrew/bin/himalaya envelope search --account default --page-size 60 date 2026-12-21 2>&1 | head -60
- Tool: terminal, status: ok, duration: 1427 ms, no error
- Task ID: cron:4146a8cc1cca:2fb26c63567c408ea2a3bbf870f923a3
- Output is a table with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Returned emails from DIY Road Cases Store, Aikido Security, FedEx, MuseHub, Ollama, Robinhood, USAA, and cron/syncoid messages

## Concepts
- himalaya email CLI
- envelope search

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
