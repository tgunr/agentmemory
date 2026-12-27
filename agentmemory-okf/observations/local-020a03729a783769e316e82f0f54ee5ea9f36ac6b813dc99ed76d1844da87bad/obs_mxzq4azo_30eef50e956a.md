---
type: CommandRun
title: Listed Gmail envelopes via himalaya CLI
description: terminal command listing 15 recent emails from gmail account
resource: agentmemory://observation/obs_mxzq4azo_30eef50e956a
tags: ["himalaya CLI", "email envelope listing", "Gmail account", "commandrun"]
timestamp: 2026-12-23T06:00:14.244478+00:00
source: agentmemory
session_id: local-020a03729a783769e316e82f0f54ee5ea9f36ac6b813dc99ed76d1844da87bad
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to list 15 recent email envelopes from a Gmail account using the himalaya CLI email client. The command completed successfully in 710ms with no errors, returning a formatted table of email metadata including subjects, senders, dates, and sizes.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail -s 15 2&>1 | head -40
- Tool: terminal, status: ok, duration: 710ms, no error
- Task ID: cron:4146a8cc1cca:be83e34c88484ea09a5752068fc87211
- Output shows 15 email envelopes with IDs, flags, subjects, senders, dates, and sizes
- Senders include davec@mac.com, TurnKey GNU/Linux, Ground News, Quora Suggested Spaces, Plex, Maker Forums
- Email dates range from 2026-12-22 to 2026-12-23

## Concepts
- himalaya CLI
- email envelope listing
- Gmail account

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
