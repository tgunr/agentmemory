---
type: CommandRun
title: List Gmail envelopes via himalaya CLI
description: Ran himalaya envelope list for gmail account, piped through awk to show ID, sender, date, size
resource: agentmemory://observation/obs_my2o7y54_74fcff74980d
tags: ["himalaya", "Gmail", "CLI email client", "shell pipeline", "commandrun"]
timestamp: 2026-12-25T07:30:23.512418+00:00
source: agentmemory
session_id: local-0f67d69e451642175d1238e8a6517e502e09ab3cfd1832c684fa6153183fd38f
importance: 2
confidence: 1
---
# Summary

A terminal command listed Gmail email envelopes using the himalaya CLI, filtering the first 60 results with awk to display message ID, sender, date, and size. The command succeeded in 691 ms and returned a mix of newsletters, notifications, and personal emails from late December 2026. This is a routine email enumeration operation with no files modified.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 60 2>&1 | awk -F'┆' 'NR>4 {print $1,$4,$5,$6}' | head -60
- Tool: terminal, status ok, duration 691 ms, no error
- Task ID: cron:4146a8cc1cca:24072145036641618c85e9369e3ec88f
- Output shows ~60 email envelopes with columns: ID, sender, timestamp, size (KiB)
- Senders include Quora Digest, davec@mac.com, Ground News, Kilo, MyMiniFactory, Plex, VEVOR, Google AI Studio, Brilliant, and others
- Dates range from 2026-12-24 to 2026-12-25 across multiple timezones (-06:00, +00:00, +09:00, -08:00)

## Concepts
- himalaya
- Gmail
- CLI email client
- shell pipeline

_Importance: 2 · Confidence: 1_
