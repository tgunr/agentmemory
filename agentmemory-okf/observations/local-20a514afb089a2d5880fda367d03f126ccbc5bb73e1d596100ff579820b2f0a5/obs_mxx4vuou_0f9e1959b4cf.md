---
type: CommandRun
title: Cron-triggered Himalaya Gmail envelope list executed
description: Terminal command listed 30 Gmail envelopes successfully
resource: agentmemory://observation/obs_mxx4vuou_0f9e1959b4cf
tags: ["Himalaya email CLI", "Gmail API envelope listing", "cron scheduled task", "terminal command execution", "commandrun"]
timestamp: 2026-12-21T10:30:15.582859+00:00
source: agentmemory
session_id: local-20a514afb089a2d5880fda367d03f126ccbc5bb73e1d596100ff579820b2f0a5
importance: 5
confidence: 1
---
# Summary

A cron job executed the himalaya CLI to list Gmail email envelopes. The terminal command succeeded, returning a formatted table of recent messages including multiple "Re: Hermes Agent" threads from davec@mac.com and other newsletters.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 30 2&>1
- Tool: terminal; status: ok; is_error: false; duration: 779 ms
- Task ID: cron:4146a8cc1cca:7af9e565901e4626841afb3f3c676e37 indicates a scheduled cron job
- Output table includes emails from davec@mac.com (Re: Hermes Agent), Quora Digest, Team Tailscale, and Nextdoor Local News
- Email IDs range from 114826 to 114814 with dates from 2026-12-20 to 2026-12-21
- Output was truncated after approximately 14 rows of the 30-row page

## Concepts
- Himalaya email CLI
- Gmail API envelope listing
- cron scheduled task
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
