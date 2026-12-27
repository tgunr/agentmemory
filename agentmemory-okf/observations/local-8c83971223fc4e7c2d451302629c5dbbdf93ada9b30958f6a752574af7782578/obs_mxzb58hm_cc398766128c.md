---
type: CommandRun
title: himalaya email envelope search across two accounts
description: Searched gmail and default accounts for messages after 2026-12-21 excluding davec
resource: agentmemory://observation/obs_mxzb58hm_cc398766128c
tags: ["himalaya CLI", "email envelope search", "IMAP mail client", "commandrun"]
timestamp: 2026-12-22T23:01:03.418304+00:00
source: agentmemory
session_id: local-8c83971223fc4e7c2d451302629c5dbbdf93ada9b30958f6a752574af7782578
importance: 3
confidence: 1
---
# Summary

Ran himalaya envelope search against gmail and default accounts using query "after 2026-12-21 and not from davec" with width 200 and size 100. The gmail portion returned a table of recent emails from senders such as Plex, Maker Forums, Ground News, Nextdoor, and Quora, all dated 2026-12-22. Output was capped at 40 lines so the default account results after the separator were not captured.

## Facts
- Command: cd /tmp; /opt/homebrew/bin/himalaya envelope search --account gmail -s 100 -w 200 "after 2026-12-21 and not from davec" 2&>1 | head -40; echo ===; /opt/homebrew/bin/himalaya envelope search --account default -s 100 -w 200 "after 2026-12-21 and not from davec" 2&>1 | head -40
- Status: ok, duration 2297ms, error_message: null, is_error: false
- Gmail results table returned emails including Plex sign-in (ID 114926, 22:43 UTC), Maker Forums Summary (114924), Ground News (114923), Nextdoor (114922), Quora Digest (114920, 114896)
- Email dates observed range from 2026-12-22 08:14 to 2026-12-22 22:43 UTC
- Output truncated by head -40; default account results after the === separator were not visible

## Concepts
- himalaya CLI
- email envelope search
- IMAP mail client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
